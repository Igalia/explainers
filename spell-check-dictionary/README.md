# Explainer: Spell Check Custom Dictionary API

## Authors
- [Ziran Sun](mailto:zsun@igalia.com)
- [Brian Kardell](mailto:bkardell@igalia.com)
- Jihye Hong

---

## Table of Contents

- [Introduction](#introduction)
- [User‑Facing Problems](#userfacing-problems)
- [Goals](#goals)
- [Non-Goals](#non-goals)
- [Proposed Approach](#proposed-approach)
  - [Delivery plan](#delivery-plan)
- [Alternatives Considered](#alternatives-considered)
  - [1. An `ObservableArray` Type for the Dictionary](#1-an-observablearray-type-for-the-dictionary)
  - [2. A SetLike interface](#2-a-setlike-interface)
  - [3. A Unified `CustomDictionary` Across Features](#3-a-unified-customdictionary-across-features)
  - [4. Declarative `<link>`](#4-declarative-link)
  - [5. DOM subtree scoped](#5-dom-subtree-scoped)
- [Accessibility, Internationalization, Privacy & Security](#accessibility-internationalization-privacy--security)
- [Relationship to Other Tools & APIs](#relationship-to-other-tools--apis)
  - [Built-in AI APIs (Proofreader)](#built-in-ai-apis-proofreader)
  - [Browser Extensions (Grammarly)](#browser-extensions-grammarly)
  - [Callback-based spell check providers](#callback-based-spell-check-providers)
- [Stakeholder Feedback / Opposition](#stakeholder-feedback--opposition)
- [Future Work](#future-work)
- [References & Acknowledgements](#references--acknowledgements)

---

## Introduction

Browsers provide spell checking by comparing text against built‑in dictionaries (local or server‑side). This works well for general language, but breaks down on pages that rely heavily on domain‑specific terminology—product names, proper nouns, fictional universes, technical jargon, and other vocabulary that is valid *in context* but absent from standard dictionaries.

Some browsers let users address this by maintaining a personal custom dictionary through browser settings, but there is currently no way for a page to supply its own domain-specific vocabulary programmatically — meaning authors have no way to prevent their users from seeing distracting false positives for the spell checking of words that are perfectly valid in context.

This proposal introduces a SpellCheckCustomDictionary API that lets pages provide  a per-document, programmatically managed dictionary that works alongside existing browser and user provided dictionaries to suppress false positives for domain-specific terms.

---

## User‑Facing Problems

Spell checkers routinely flag words that are correct within a site’s domain but unknown to general dictionaries. Examples include:

- A Pokémon wiki containing names like *Pikachu* or *Charmander*.
- A financial analysis dashboard referencing company‑specific product names or tickers.
- A medical or scientific tool using specialized terminology.

False positives in these contexts are distracting, frustrating, misleading, and might even cause users to lose trust. While browsers allow users to add words via their personal custom dictionary in browser settings, this requires manual intervention for every user on every site, and is not a realistic solution for domain-specific vocabulary that the page author already knows is valid.

---

## Goals

* Allow pages to suppress false spell-check positives for domain-specific vocabulary without requiring actions from users.
* Leave all existing spell-check behavior — including browser, OS, and user dictionaries — completely unchanged. This API adds a layer; it does not replace or interfere with anything.
* Provide a solution which, while not specifically about autocomplete, autocorrect or spelling suggestions, also can potentially inform and or integrate with other proposals. That is, to offer something that is not in conflict with those as possible future goals.

## Non-Goals

* This API does not itself aim to address spell-check suggestions, autocorrect, or AI proofreading features.
* Exceeding the language-targeting capabilities of the existing browser custom dictionary. Words added via this API apply across all user-enabled languages, exactly as they do today for user-added words — no more, no less. ([Step 2](#delivery-plan)'s optional `lang` only selects which case forms an entry accepts; it does not restrict where the entry applies.)
* Changing which text is checked, such as skipping URLs, email addresses or code. That stays with the user agent and markup (`spellcheck="false"`); the dictionary only affects whether a word the spell checker finds is accepted.

## Proposed Approach

We propose the addition of a new `SpellCheckCustomDictionary` object accessible via `document.spellCheckCustomDictionary`, where users can manage sets of "words" via calls to its methods `addWords()` and `removeWords()`.


```
[
    Exposed=Window,
    SecureContext
] interface SpellCheckCustomDictionary {
    undefined addWords(sequence<DOMString> words);
    undefined removeWords(sequence<DOMString> words);
};

partial interface Document {
    [SecureContext, SameObject] readonly attribute SpellCheckCustomDictionary spellCheckCustomDictionary;
};
```

Example:

```js
document.spellCheckCustomDictionary.addWords(["Igalia", "Wolvic", "spidermonkey"]);

document.spellCheckCustomDictionary.removeWords(["Wolvic", "spidermonkey"]);

```
**Note:** On platforms whose native spellcheck APIs distinguish *ignored* from *learned* words (e.g. *NSSpellChecker.ignoreWord:inSpellDocumentWithTag:* on macOS, *UITextChecker.ignoredWords* on iOS, and *mIgnoreTable* in Firefox), *learned* words are added permanently to the user's persistent dictionary, whereas *ignored* words are held only in a transient, in-memory list. This web API maps only to the **ignored** semantics. Moreover, it exposes an explicit ```removeWords()``` and is *more tightly scoped* to the ```Document```.

**Note:** Both ```addWords()``` and ```removeWords()``` are essential for this interface. We need ```removeWords()``` to retract mistakes, mirror user unmarks, and prevent the dictionary from growing unboundedly. For single page applications particularly, as the document is the whole session, when view switches, without ```removeWords()```, every view's vocabulary leaks into subsequent views. Native ignore lists are effectively add-only. A page-driven, long-lived document does not get the automatic reset that native ignore lists have, so it needs an explicit removal primitive to scope vocabulary to the current view and to bound growth.

**Note:** The custom dictionary is strictly **additive** and should not modify any underlying dictionary, such as OS dictionary in macOS.

**Note:** "words" is defined loosely. Entries are validated after normalization (see below): an entry that is empty or padded with whitespace is ignored. User agents may also set their own limits on the length of an entry and on the number of entries a document can add. Entries containing spaces or punctuation are accepted, but might never match (see below).

**Note:** A word in the page is matched against the dictionary's entries as Chromium's and Firefox's custom dictionaries do today, except that differences that come from the keyboard, input method or tool rather than from the choice of word do not block a match. The word and each entry are compared after language-neutral normalization, in this order:

* **Invisible characters removed.** Characters with the Unicode property [Default_Ignorable_Code_Point](https://www.unicode.org/reports/tr44/#Default_Ignorable_Code_Point), such as soft hyphens (U+00AD), bidirectional marks like LEFT-TO-RIGHT MARK (U+200E) and variation selectors, which select a glyph but not a different character, are not displayed and do not change how a word is spelled, but tools often insert them and copy and paste carries them along. They are removed, except ZERO WIDTH NON-JOINER (U+200C) and ZERO WIDTH JOINER (U+200D), which are part of correct spelling in some languages, such as Persian and Indic scripts, and COMBINING GRAPHEME JOINER (U+034F), which keeps combining marks in an order that NFC would otherwise change, for example in Hebrew.
* **Width folded.** Characters whose [compatibility decomposition](https://www.unicode.org/reports/tr44/#Character_Decomposition_Mappings) is tagged `<wide>` or `<narrow>` are replaced by it, so full-width "Ｗｏｌｖｉｃ" matches "Wolvic" and half-width katakana "ｶﾞｲﾄﾞ" matches "ガイド". Which width appears usually depends on the input method's mode, not on the author's choice of word. No other compatibility mappings (full NFKC) are applied, because ligatures, superscripts and mathematical letters can be deliberate, and hiragana and katakana are not mapped to each other, because writing a word in one or the other is a choice of spelling (ネコ and ねこ are both used for "cat").
* **Unicode normalization (NFC).** The same word typed through different keyboards or input methods still matches. For example, "Pokémon" written with a precomposed `é` (U+00E9) and with `e` plus a combining acute accent (U+0065 U+0301) look identical, and an entry added in one form suppresses the other. This follows the HTML Standard's guidance for matching `<datalist>` suggestions, which also asks for Unicode normalization, with reference to [Character Model for the World Wide Web: String Matching](https://www.w3.org/TR/charmod-norm/).

Normalization applies throughout the API: entries are stored normalized, `removeWords()` removes the normalized form, and any per-word length limit applies to it. Today's custom dictionaries do little of this: Chromium compares exact code points, and Firefox only removes soft hyphens and replaces curly apostrophes with straight ones before checking, although Chromium, when it checks with Hunspell, normalizes text with NFKC before checking it against its built-in dictionaries. Spell-checking engines leave the rest to configuration: a [Hunspell](https://github.com/hunspell/hunspell/blob/master/man/hunspell.5) dictionary can list characters to remove (`IGNORE`) and replacements to apply to the text (`ICONV`, which the English dictionaries use to map curly apostrophes to straight ones), and [Aspell](http://aspell.net/man-html/The-Options.html) applies Unicode normalization unless it is turned off, so results today depend on the engine and dictionary.

Matching applies to the words the spell checker finds. How text is split into words is implementation-defined and can differ between languages and user agents; for example, whether "don't" or "e-mail" is one word or two. Text is split into words before normalization, so removing invisible characters never joins two words or moves a word boundary. Some invisible characters, such as ZERO WIDTH SPACE, separate words, so text containing one is generally checked as two words and doesn't match an entry for the whole word. An entry containing a space or other separator, such as "New York", will generally not match any word.

Otherwise, matching is exact:

* **Case-sensitive.** `addWords(words)` exempts each word as written. (Some system dictionaries, such as Apple's, which Safari uses and which Chrome on macOS also writes to, are reported to match without regard to case.) Adding "Pikachu" does not suppress "PIKACHU" or "pikachu"; authors who need several capitalizations add each one. Exact matching is immediately useful for acronyms and fixed spellings. Some language-specific forms are already reachable: authors can generate them with ECMA-402 (`"istanbul".toLocaleUpperCase("tr")` gives "İSTANBUL") and add them. Entries only ever remove flags, so adding forms for several languages cannot cause a correct word to be flagged; the cost is at most a missed flag where a form is wrong in another language. Case matching as an option is the second step; see [Delivery plan](#delivery-plan).
* **No stemming.** Each inflected form is a separate entry. Adding "anaerobe" does not suppress "anaerobes".
* **Apostrophes are not folded.** RIGHT SINGLE QUOTATION MARK (U+2019), which smart-quote features insert, and APOSTROPHE (U+0027) are different characters, and Unicode normalization does not map one to the other, partly because U+2019 is also a closing quotation mark and some languages prefer one form or use yet another character. A page that expects both forms adds both. Folding them could be added later without breaking existing pages, since it would only ever remove flags.

See [Future Work](#future-work) for other ways richer matching could be layered on later.

The new dictionary has two key characteristics:

* *Per-document lifecycle*. The dictionary exists only for the lifetime of the document. Closing the tab or navigating away discards it entirely.
* *Render-process managed*. Unlike the browser's custom dictionary, which lives in browser settings and is global across all pages, this dictionary is scoped to the document and controlled entirely by page script.

Browsers implement spell checking differently across operating systems.  This API is designed to layer cleanly on top of all of them.

<details>
	<summary><strong>Implementation notes</strong></summary>

The existing spell-check pipeline is unchanged. The custom set is consulted only when results are reconciled: a token that would otherwise be flagged is suppressed if it matches an entry in the document's custom dictionary, using the matching rules described above. The check is strictly **additive**; that is, the custom dictionary can only suppress a flag, never create one. A word that overlaps with an underlying dictionary is expected and inert. `removeWords()` affects only the custom set and never the underlying dictionaries, so removing an overlapping word does not cause it to be flagged.

Chromium's implementation is being updated to normalize words as described above, both when they are stored and when a flagged word is looked up, and to have `addWords()` clear existing spelling markers under every spelling of an added word that normalizes the same way ([crbug.com/428005649](https://crbug.com/428005649)).

How a word gets added so it is no longer flagged depends on the operating system, and the behavior is inconsistent. On some platforms such words are learned directly into a global, system-wide dictionary that persists and is shared with every application on the device; on others they are kept by the browser. This API sidesteps that entirely: rather than write into any underlying engine or system dictionary, the browser applies the custom dictionary as a suppression step over whatever results an engine returns. The dictionary lives **entirely within the browser, scoped to a single document**. Therefore, added words only filter what the browser renders, never persist beyond the document’s lifetime, and never leak into the OS spellchecker or other applications.

</details>

### Delivery plan

The work is delivered in two steps.

**Step 1 (this proposal).** Language-neutral normalization with case-sensitive matching, as described above. This settles what an entry is, how it is stored and how it matches, and it is enough for names, identifiers, acronyms and other words with a fixed spelling. `addWords()` and `removeWords()` take only the list of words.

**Step 2 (planned follow-up): case matching.** `addWords(words, { caseMatching, lang })` adds an optional options dictionary, with an optional `lang`. `caseMatching` takes `"exact"` (the default, which is Step 1's behavior), `"capitalization"` or `"insensitive"`.

* `"capitalization"` accepts the entry as written or in all capitals, and an all-lowercase entry also with its first letter capitalized: `"wolvic"` accepts `"Wolvic"` and `"WOLVIC"`, and `"iPhone"` accepts `"IPHONE"`, but `"Paris"` never accepts `"paris"`, `"iPhone"` never accepts `"Iphone"` or `"IPhone"`, and `"wolvic"` never accepts `"WOLvic"`.
* `"insensitive"` accepts any capitalization, so `"Paris"` also accepts `"paris"`.

Each mode has a precedent: `"exact"` is how Chromium's and Firefox's custom dictionaries behave, `"capitalization"` follows Hunspell's rule for its own dictionaries, and `"insensitive"` matches how some system dictionaries, such as Apple's, reportedly behave.

Case forms come from Unicode's default case mappings and, when `lang` is given, also from that language's: with `{ caseMatching: "capitalization", lang: "tr" }`, `"istanbul"` also accepts `"İSTANBUL"` and `"İstanbul"`. The language describes the word, not the text, so these forms apply in text of any language and the browser never needs to know the text's language.

This moves the work of generating forms (see the case-sensitivity note under the matching rules above) from authors to the platform, with no changes to the platform spell checkers, and makes the correct result the easy one.

Step 2 is planned now so that Step 1 does not get in its way:

* **No behavior change for existing pages.** `"exact"` is the default, so pages written for Step 1 behave the same.
* **Additive API.** The options dictionary is a new optional argument; the Step 1 signature stays valid. HTML did the same with [`focus()`](https://html.spec.whatwg.org/multipage/interaction.html#dom-focus), which took no arguments until `FocusOptions` (`preventScroll`) was added: browsers without it ignore the argument and focus as before. Likewise, a browser that implements only Step 1 ignores the options and matches exactly, so the worst case is a word that stays flagged.
* **It only removes flags.** Case matching only widens what an entry accepts, so it can never cause a correct word to be flagged.
* **Same normalization.** Case forms are derived from the entry and then normalized as in Step 1, so stored entries and `removeWords()` work the same way.

**Open question.** How `removeWords()` interacts with case modes, for example whether removing `"WOLVIC"` affects an entry `"wolvic"`, is to be settled with Step 2; removing the word as added always removes its entry.

It is a separate step because it needs decisions Step 1 does not: which Unicode case mappings apply (the default mappings and language-specific ones, such as Turkish dotted İ), how the capitalized form of a word is defined (Unicode titlecasing lowercases the rest of the word, so it cannot be used directly), and whether these belong in HTML or in ECMA-402, which has no titlecasing today. Until then, authors can generate forms with `toLocaleUpperCase()` and add them.

## Alternatives Considered

### 1. An `ObservableArray` Type for the Dictionary
<details>

The Spell Check Custom dictionary is a collection of word strings. One option is to introduce an array attribute to represent the dictionary. Since the dictionary is mutable, an `ObservableArray` type as suggested [here](https://github.com/WebAudio/web-speech-api/pull/169#issuecomment-3006838443) could be ideal.

`ObservableArray` offers developers great choices of standard Array methods. This provides the convenience of manipulating the dictionary with functionalities by calling standard Array methods. However, we decided not to take this route because it re-exposes the read surface this API withholds. As [TAG review comments](https://github.com/w3ctag/design-reviews/issues/1191) noted, "All of the spell check-related things are carefully designed to not be observable, it might be good to not have additional methods to see inside". The write-only `addWords()`/`removeWords()` pair exists precisely so there is no enumerable object to probe.

</details>

### 2. A SetLike interface
<details>
For the interface, a natural alternative would be `SetLike<DOMString>`, a Set-shaped surface (`add`, `delete`, `has`, `size`, `clear`, iteration) — familiar to authors who know JavaScript's `Set`. However, we chose not to use it because:

* Privacy would be compromised. Exposing the read operations of the interface lets any script with access to the dictionary enumerate or probe its contents.
* Batch shape matches caller intent and scales. SetLike's ```add(value)``` is single-element. In most common use cases, callers push lists, so on a SetLike surface they end up coalescing via ```forEach```. The bespoke ```addWords(sequence<DOMString>)``` we propose matches caller intent, batches cleanly, and remains a single operation.
* The cost of a bespoke surface is a small ergonomic one — authors learn ```addWords / removeWords``` instead of ```add / delete```.

</details>

### 3. A Unified `CustomDictionary` Across Features
<details>

Domain-specific vocabulary matters beyond spell checking. The [Web Speech Contextual Biasing API](https://github.com/WebAudio/web-speech-api/blob/main/explainers/contextual-biasing.md) addresses somewhat similar needs for transcription, and text-to-speech may eventually need pronunciation hints for the same terms. The proposed [Proofreader API](https://github.com/webmachinelearning/proofreader-api?tab=readme-ov-file#interaction-with-other-browser-integrated-proofreading-features) also has a need for some kind of related features, as would, for example [translation APIs](https://github.com/webmachinelearning/translation-api/issues/9).

Abstractly, a shared `CustomDictionary` abstraction could in principle serve all of these. However, we decided against this for the following reasons:

* Chromium already ships the Web Speech biasing feature unprefixed, and Firefox is close behind, leaving little room for redesign.
* Browsers can already choose to treat Web Speech terms as valid for spell checking (or vice versa) without any additional API surface, or via later convenience methods.  That is, if it is clear this is always desired - but it is not.

Authors who want to share vocabulary between both APIs today can do so:

```javascript
document.spellCheckCustomDictionary.addWords(recognition.phrases.map(p => p.phrase));
```

If this pattern is still taxing or inefficient, we can always consider adding a convenience method later. For now, keeping the API minimal helps avoid premature abstraction.
</details>

### 4. Declarative `<link>`
<details>
A natural question is whether we could just make this declarative.  Perhaps something like:

```
<link rel="custom-dictionary" href="lotr.words">
```

This would have several advantages in that it is very easy for authors to use in most cases, gets link semantics, preloading, and CORS handling for free, and needs no script.

Given such a tag, we technically wouldn't even need an additional API surface as adding a link would add words to the dictionary and removing the link would remove them.

On balance, though, there are advantages to a JavaScript based interface and we believe it's worth doing that first for two reasons:

  * As shown above, it makes it easier and more efficient to share terms among APIs with similar needs
  * We currently lack a `rel` type or agreed serialization format, which also generally happen in a different space of browser architecture. `fetch` and `json` are pretty easy ways to achieve mostly similar results and require nothing new.
  * Some use cases involve runtime-fetched vocabularies — e.g., a financial-news application receiving symbol lists from a server, where words arrive in a JavaScript execution context and ```addWords(response)``` is the direct path. A declarative form would either require server-side rendering of the word list (not always feasible when content is per-user or per-session) or amount to writing JavaScript that creates DOM nodes to declare words — strictly more roundabout than the imperative call.

Given this, while we believe it is a potentially worthwhile pursuit in future iterations, it makes the most sense to begin with the imperative API.
</details>

### 5. DOM subtree scoped

<details>
Choosing scope for the API largely depends on use cases. For example, Document-scoped is enough for whole-page vocabularies, while subtree-scoped wins when multiple forms on one page need distinct vocabularies, or when web components want isolation. We would say that Document scope and DOM-subtree scope are not mutually exclusive — document scope is merely the simplest form, which we can continue to build on more specifically in the future if desired.

We propose to proceed with document-scoped first as it's a more conservative, easier-to-spec choice, while leaving the door open for adding a partial interface HTMLElement later if multi-vocabulary scenarios emerge (See [Future Work](#future-work))
</details>

---

## Accessibility, Internationalization, Privacy & Security

### Accessibility
This API has no direct effect on the accessibility tree or assistive technology. Reducing false spell-check positives may modestly benefit users who rely on screen readers, by reducing noise from incorrectly flagged words being announced as errors.

### Internationalization
Words added via this API apply across all user-enabled languages, matching the behavior of the existing browser custom dictionary. Sites can simply load different dictionaries as appropriate if desired. No language-targeting beyond what already exists is introduced: [Step 2](#delivery-plan)'s optional `lang` only selects which case forms an entry accepts; it does not restrict where the entry applies.

Following [review by the W3C Internationalization Working Group](https://github.com/w3c/i18n-actions/issues/222) on the [HTML pull request](https://github.com/whatwg/html/pull/12590), the specification asks user agents to compare words after removing invisible characters (other than CGJ, ZWJ and ZWNJ), folding character width and applying Unicode NFC normalization, so that differences in encoding, invisible characters and width (for example precomposed versus decomposed accented letters, Hangul syllables versus conjoining jamo, a soft hyphen inside a word, or full-width Latin letters) are not treated as different words. This normalization is language-neutral, so it does not depend on the user's or the page's language. Matching remains case-sensitive and does not stem or decline words, so authors of content in heavily inflected languages need to add each form they use, and language-specific capitalizations can be generated with ECMA-402. Language-aware case matching is planned as the second step; see [Delivery plan](#delivery-plan).

**Known limitations.** A list of words that match exactly, even after normalization, serves some languages much better than others, and Step 1 does not solve this:

* *Inflection.* Languages that decline or conjugate heavily, such as Russian (книга, книги, книгу, книгой, …), Finnish or Arabic, need every form added as its own entry.
* *Agglutination, compounds and attached words.* The word the spell checker finds may be a combination the page cannot list in advance. Some languages build words by joining many affixes, as Finnish, Turkish and Inuktitut do. Some join words into compounds, as Finnish *sana* ("word") and *kirja* ("book") form *sanakirja* ("dictionary"). In others, short words attach to the next word, as Arabic و ("wa", "and") does.
* *Scripts without spaces.* For Chinese, Japanese, Thai, Khmer and similar scripts, words are found by the spell checker's own segmentation, where it checks them at all; an entry matches only if it is the same as a segment the spell checker produces.
* *Language of the text.* Browsers mostly choose the languages text is checked against from the user's or the system's settings rather than from the page's `lang` attributes, which serves multilingual users poorly. This API neither changes that nor depends on it.

None of these are blocked by Step 1. Matching language-specific forms needs the entry's language, which [Step 2](#delivery-plan) adds, and stemming or affix handling could build on the same `lang` (see Fuzzy matching under [Future Work](#future-work)).

**Language metadata.** The W3C Internationalization Working Group suggested giving entries an optional language at both the dictionary and the word level from the start, even before any behavior depends on it, possibly with each entry represented as a [single-language string](https://www.w3.org/TR/string-meta/) carrying its value, language and direction. Step 1 keeps entries as plain strings and adds no options argument: an argument with no defined effect could not be tested or relied on, and adding an optional argument later does not break existing pages. Step 2 adds `lang` to each `addWords()` call, which also gives each word a language, since a page can call `addWords()` once per language. If per-word objects become necessary, for example to carry other metadata, `addWords()` can be extended to accept them alongside strings.

### Privacy

- **Transient data.** The custom dictionary is discarded when the document or tab closes.

- **No dictionary probing.** This API exposes no read method to script and a page can only observe words it supplied itself. A known issue with a highlight side channel — which lets a page probe dictionary membership by timing `::spelling-error` / `::grammar-error` highlight rendering — is being addressed in [css-pseudo `#highlight-security`](https://drafts.csswg.org/css-pseudo/#highlight-security) and the [user-dictionary-leaks proposal](https://github.com/explainers-by-googlers/user-dictionary-leaks). The same highlight side channel could, in principle, be used to *guess the contents of the custom set itself*, so closing that side channel would benefit this API too.

- **The dictionary is local to the document it's associated with.** Details are discussed at [The Per‑Document Design in Chromium](https://docs.google.com/document/d/1ND1a1Z4i6kXMHqMwEyRkHSj5VVTWgX5Ya0aNLgVQYGw/edit?tab=t.0#heading=h.kmfizh6cwyy4)


### Security

- **No new network exposure.** The API does not require network access and does not introduce new privacy risks.

- **Third-party iframes.** Because the dictionary is scoped per document, every iframe — including cross-origin, third-party frames — gets its own independent dictionary. An embedded third party can only add or remove words for *its own* document. A detailed discussion for the Chromium case can be found at [The Per‑Document Design in Chromium](https://docs.google.com/document/d/1ND1a1Z4i6kXMHqMwEyRkHSj5VVTWgX5Ya0aNLgVQYGw/edit?tab=t.0#heading=h.kmfizh6cwyy4).

- **Resource Limits and Abuse Mitigation**

It is noted that rapid `addWords()` / `removeWords()` churns can cause waste of resources. To prevent a page from flooding or abusing the dictionary, it is recommended to introduce:
  - Implementation-defined limits — a user agent may cap the number of words and the length of each word.
  - Well-defined behavior at the limit — surplus words are ignored rather than corrupting existing state or breaking the page.

## Relationship to Other Tools & APIs

### Built-in AI APIs (Proofreader)

The [Proofreader API](https://github.com/webmachinelearning/proofreader-api) explainer references this API as a potential model for handling proper names and acronyms, while stating it is "moving forward without integration with custom dictionaries until further exploration and evaluation are done." We take the same position from this side — the features are complementary but should ship independently first — for a few reasons:
- **Different operations.** This API suppresses a spell-check flag by matching a flat string set layered over the platform spellchecker. A proofreader is generative and contextual; "accept this word" from a proofreader is a fuzzier operation than "don't flag this token," and is not simply a set-membership test.
- **The surfaces are still early**. Questions are better resolved once both APIs are more settled.

### Browser Extensions (Grammarly)
Writing-assistant extensions such as *Grammarly* and *LanguageTool* run their own checking engine, independently of the browser's built-in spellchecker. Because this API layers onto the *built-in* spellchecker, it should not have automatic effect on these extensions: an extension neither consults nor is bound by the page's custom dictionary, and keeps using its own per-user vocabulary.

### Callback-based spell check providers

A different approach lets a page *act as* the spell checker rather than adjust the browser's. At the time of writing, Gecko has an experimental prototype ([bug 2101599](https://bugzilla.mozilla.org/show_bug.cgi?id=2101599), behind a pref): the page registers a callback that receives batches of words from editable text and returns a verdict for each, `"correct"`, `"misspelled"` or `"default"`. Words the page leaves at `"default"` keep the browser's result.

This addresses a real gap that this API does not. Languages with rich inflection and compounding, such as Finnish, can't be covered by a list of words. Where a browser has no good checker for a language, a page-supplied checker is a reasonable answer. We see that as a separate problem from the one this API solves, for a few reasons:

- **Different operations.** This API adds vocabulary to the browser's checker: a page can only *exempt* words. A provider decides the verdict itself, including marking words the browser accepts.
- **Different properties.** This API is write-only. No page script runs while checking. It exposes nothing to read back, and cannot add markers or override words the user added to their own dictionary. A provider needs page script for every batch. As prototyped, its verdicts also replace the browser's result for the words it handles, so it would need its own answers on how far that should reach.
- **Different design questions.** A provider needs answers on how text is split into words for languages without spaces, how long markers wait for a slow page or one that never answers, how suggestions work for words the page marks misspelled, and whether the user can tell which markers came from the page. As prototyped, being called at all also reveals whether the user has spell checking turned on. None of these questions arise for a word list.

The two approaches are not mutually exclusive. A site could use `addWords()` for its vocabulary and a provider for a language the browser doesn't support, and shipping this API doesn't preclude a provider later. We'd rather keep this API small and safe for the common case of product names, jargon and proper nouns, and leave a provider to be considered as a separate proposal.

## Stakeholder Feedback / Opposition

| Stakeholder | Signal |
|-------------|--------|
| Chrome | Positive — implementation in progress |
| Safari | https://github.com/WebKit/standards-positions/issues/646 |
| Firefox | https://github.com/mozilla/standards-positions/issues/1384 |
| TAG | [Satisfied with Concerns](https://github.com/w3ctag/design-reviews/issues/1191) |

---

## Future Work

The current proposal is intentionally minimal in scope. A few directions have come up during discussion that we think are worth pursuing, but only once the core API has shipped and settled:

* **Declarative authoring.** A `<link rel="custom-dictionary" href="...">`-style declarative form (see [Alternatives Considered §4](#4-declarative-link)) could make the common case easier to author and get preloading, CORS, and link semantics for free. We'd want an agreed serialization format before pursuing this, and an answer to the question of whether more specific subtree-scoped dictionaries make sense.

* **Subtree-scoped dictionaries.** Today the dictionary is scoped to the whole `Document`. A `partial interface HTMLElement` (see [Alternatives Considered §5](#5-dom-subtree-scoped)) could let pages scope distinct vocabularies to individual forms or web components, for cases where a single page legitimately needs more than one vocabulary at once.  Note that this is neither how user dictionaries work today, nor is it currently well supported in spell-checking with regard to languages in general.  In API terms this could be an element-level dictionary, or a further member of the `addWords()` options dictionary planned for case matching in [Step 2](#delivery-plan). That options dictionary's `lang` describes the word, not where it applies, so restricting entries to text in a given language would need a separately named member.

* **Fuzzy matching.** Today the dictionary is based on exact matches (after normalization) for many reasons laid out in other sections.  This is not always the most author convenient way to express things, and in fact does not offer real solutions for some languages.  It also means that the list is generally not integrated with spelling _suggestions_.  These are different features, and at most would ideally share some _source_ list.  We propose that there are opportunities to identify source lists in a few possible ways ([simple partial matching](https://github.com/Igalia/explainers/issues/94), or even fuller solutions like hunspell, etc), and that we can identify these at a later time.  Exact matching should always still be possible, so let's start there.

* **Convenience integration with related APIs.** Sharing vocabulary with the [Web Speech Contextual Biasing API](https://github.com/WebAudio/web-speech-api/blob/main/explainers/contextual-biasing.md), translation APIs, or a future [Proofreader API](https://github.com/webmachinelearning/proofreader-api) integration is possible today by passing the same word list to both APIs manually. If this pattern proves common or inefficient in practice, a convenience method to share vocabulary across APIs could be considered later.

* **Per-word metadata, such as pronunciation.** The W3C Spoken Presentation Task Force asked for an IPA field so that assistive technologies can pronounce added words. Pronunciation is outside the scope of spell checking, but if `addWords()` later accepts per-word objects (see *Language metadata* under [Internationalization](#internationalization)), such fields could be added there, or the same word list could be passed to a pronunciation API, as described above for related APIs.

* **Resource-limit standardization.** Limits on word count and word length are currently left implementation-defined. As implementations gain experience, it may be worth revisiting whether these limits should be more tightly specified for interoperability.

None of these are required for an initial, useful version of the API, and we'd rather ship a small, well-understood surface first than delay on speculative extensions.

---

## References & Acknowledgements

* Chromium design document: [The Per‑Document Design in Chromium](https://docs.google.com/document/d/1ND1a1Z4i6kXMHqMwEyRkHSj5VVTWgX5Ya0aNLgVQYGw/edit?tab=t.0#heading=h.kmfizh6cwyy4)
* [Web Speech Contextual Biasing API](https://github.com/WebAudio/web-speech-api/blob/main/explainers/contextual-biasing.md)
* [Hunspell library](https://hunspell.github.io/)
* [Cocoa Spell Checking API](https://developer.apple.com/documentation/appkit/nsspellchecker)
* [Windows native spellcheck API](https://learn.microsoft.com/en-us/windows/win32/api/spellcheck/)
* [MacOS system-level dictionaries](https://teamdev.com/jxbrowser/docs/guides/spell-checker/)
* [Android's system-level spellchecker](https://developer.android.com/reference/android/view/textservice/TextServicesManager)
* [individual Keyboard App](https://support.google.com/gboard/answer/6380730?hl=en&co=GENIE.Platform%3DAndroid)
* [translation APIs proposal](https://github.com/webmachinelearning/translation-api/issues/9)
* [Proofreader API](https://github.com/webmachinelearning/proofreader-api?tab=readme-ov-file#interaction-with-other-browser-integrated-proofreading-features)
* [Grammarly privacy and security](https://support.grammarly.com/hc/en-us/articles/20916119474829-Privacy-and-security-FAQs)
* [LanguageTool](https://languagetool.org/dev)
* [Preventing User Dictionary Leaks via `::spelling-error` and `::grammar-error` (user-dictionary-leaks explainer)](https://explainers-by-googlers.github.io/user-dictionary-leaks/)
* [WebKit standards-position #546 — User dictionary leaks via spelling/grammar pseudo-elements](https://github.com/WebKit/standards-positions/issues/546)
* [CSS Pseudo-Elements — Highlight Security](https://drafts.csswg.org/css-pseudo/#highlight-security)
- Many thanks for valuable feedback and advice from reviews and collaborators across standards groups.
