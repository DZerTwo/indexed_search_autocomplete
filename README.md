# Indexed Search Autocomplete

## TYPO3 Extension `indexed_search_autocomplete`

[![TYPO3 13](https://img.shields.io/badge/TYPO3-13-green.svg)](https://get.typo3.org/version/13)
[![TYPO3 14](https://img.shields.io/badge/TYPO3-14-green.svg)](https://get.typo3.org/version/14)
[![Donate](https://img.shields.io/badge/Donate-PayPal-yellow.svg)](https://www.paypal.me/INGENIUMDESIGN/)
[![Latest Stable Version](https://poser.pugx.org/id/indexed-search-autocomplete/v/stable)](https://packagist.org/packages/id/indexed-search-autocomplete)
[![Monthly Downloads](https://poser.pugx.org/id/indexed-search-autocomplete/d/monthly)](https://packagist.org/packages/id/indexed-search-autocomplete)
[![License](https://poser.pugx.org/id/indexed-search-autocomplete/license)](https://packagist.org/packages/id/indexed-search-autocomplete)

Extends the TYPO3 Core Extension Indexed_Search searchform with an autocomplete feature.

## Features

* **Two suggestion modes** – `word` (individual indexed words) or `link` (ranked page results)
* **Accessible** – full WAI-ARIA combobox (`role="combobox"`, `aria-expanded`, `aria-controls`, `aria-activedescendant`, `role="listbox"`/`option`); screen readers announce the suggestion list and the active item, with complete keyboard navigation (↑/↓ + Enter)
* **Loading indicator** – lightweight CSS spinner while a request is running (no image asset)
* **Multiple search fields** on one page work independently
* **Robust** – debounced requests; superseded requests are aborted, so no stale or out-of-order results
* **Access-aware** – respects the current language and the visitor's `fe_group` access rights
* **No dependencies** – plain vanilla JavaScript, no build step, no jQuery

## Minimal Dependencies

* TYPO3 CMS 13.4 & 14.x
* PHP 8.2+
* Plain JavaScript

# Quick Install Guide

### Install the TYPO3 Core indexed_search extensions

**Step 1:** The extension works with the TYPO3 Core indexed_search extension. So please install and configure this one first. Check final, the "Word Index"  works fine!

**Step 2:** Install this plugin.

#### Installation using Composer

The recommended way to install the extension is using [Composer][1].

Run the following command within your Composer based TYPO3 project:

```
composer require id/indexed-search-autocomplete
```

#### Installation as extension from TYPO3 Extension Repository (TER)

Download and install the [extension][2] with the extension manager module.

**Step 3:** No manual TypoScript activation is required — constants and setup (including the AJAX `PAGE` endpoint, typeNum `7423794`) are loaded globally by the extension's `ext_localconf.php`. The Site Set is optional; it is not required for loading TypoScript or the autocomplete endpoint. Add "IndexedSearch Autocomplete" in `Site Management > Sites > Edit your site > Sets` if you want to use the site-scoped configuration.

**Step 4:** Outsource from the EXT:indexed_search the `Partials/Form.html` Template. Like this:
```typoscript
plugin {
  tx_indexedsearch {
    view {
      templateRootPaths.20 = fileadmin/Resources/Plugin/IndexedSearch/Private/Templates/
      partialRootPaths.20 = fileadmin/Resources/Plugin/IndexedSearch/Private/Partials/
      layoutRootPaths.20 = fileadmin/Resources/Plugin/IndexedSearch/Private/Layouts/
    }
  }
}
```

**Step 5:** Find the fluid file / code line that contains the text-input for the search-word.

**Step 6:** Add the class `'.indexed-search-autocomplete-sword'` to this text-input. Example:
```html
<f:form.textfield name="search[sword]" value="{sword}" id="tx-indexedsearch-searchbox-sword" class="tx-indexedsearch-searchbox-sword indexed-search-autocomplete-sword" />
```

**Step 7:** Now add the following line where you want the results to be displayed (_so in most of the cases below the text-input_):

**TYPO3 13.x & 14.x:**
```html
<div class="search-autocomplete-results no-results" data-mode="word" data-searchonclick="false" data-maxresults="10" data-minlength="3" data-searchurl="{f:uri.action(action: 'search', controller: 'Search', extensionName: 'IndexedSearchAutocomplete', pluginName: 'Search', pageType: '7423794')}"></div>
```

**Form.html Example TYPO3 v13.x & v14.x:**
```html
<div class="tx-indexedsearch-form">
  <label for="tx-indexedsearch-searchbox-sword"><f:translate key="form.searchFor" />:</label>
  <f:form.textfield name="search[sword]" value="{sword}" id="tx-indexedsearch-searchbox-sword" class="tx-indexedsearch-searchbox-sword indexed-search-autocomplete-sword" />
  <div class="search-autocomplete-results no-results" data-mode="word" data-searchonclick="false" data-maxresults="10" data-minlength="3" data-searchurl="{f:uri.action(action: 'search', controller: 'Search', extensionName: 'IndexedSearchAutocomplete', pluginName: 'Search', pageType: '7423794')}"></div>
</div>
```

**Step 8:** Now you can configure the plugins options with the parameters of that `<div>` (see options)

**Step 9 (optional):** The endpoint already works using `?type=7423794`. If the site uses a `PageType` route enhancer and you want a readable endpoint suffix, add only this entry under its existing `map` (keep all other settings and mappings unchanged):
```yaml
autocomplete: 7423794
```

**Upgrade hint:** If your existing `f:uri.action()` includes `noCache: 1`, remove that argument. The dedicated endpoint already disables the page cache (`search.config.no_cache = 1`); adding `no_cache=1` to the URL unnecessarily disables the TypoScript cache as well.
**Additional:** Make sure to disable Indexed-Search option "_Use MySQL specific fulltext search_", otherwise the word-suggestion won't work!

### Options

* **data-mode="word"** => the following values are possible: `word` or `link`. Depending on which option you choose, the plugin will suggest either words or links as you type. You can edit both template files at indexed_search_autocomplete/Resources/Private/Partials/ (Fluid)
* **Note:** _Autocomplete completes **single words** only. Typing a partial phrase such as `typo3 autocom` will not complete the second word — suggestions are matched against individual words stored in the `index_words` table._
* **data-maxresults="10"** => Maximum number of entries per suggestion (default: 10; the server clamps the requested value to 1–50 in both modes).
* **data-minlength="3"** => Minimum length of the trimmed input before JavaScript requests suggestions (default: 3). This is a client-side option. The current server rejects empty/non-string terms; a separate server-side minimum of 2 characters is tracked in [#37](https://github.com/ingeniumdesign/indexed_search_autocomplete/issues/37).
* **data-searchonclick="false"** => If a suggestion is selected, should this submit the form (so basically the search starts after selecting a word). Possible values are "false" or "true". 

### Suggestion box width and alignment

By default, the suggestion box is 200 px wide and its left edge is aligned with the `.search-autocomplete-results` container, not automatically with the search input. Depending on your form layout this can overlap the submit button. The default is unchanged; the box wraps long words and link titles to avoid overflowing its width.

To align the box with the input, place the search input and results container inside a wrapper (for example, `.search-field-with-autocomplete`) and keep the submit button outside that wrapper. Add site CSS after the extension stylesheet. For example, if the wrapper defines the desired input width:

```css
.search-field-with-autocomplete {
    display: inline-block;
    width: 16rem;
    max-width: 100%;
}
.search-field-with-autocomplete .indexed-search-autocomplete-sword {
    box-sizing: border-box;
    width: 100%;
}
.search-field-with-autocomplete .tx-indexedsearch-autocomplete {
    width: 100%;
    left: 0;
}
```

Adjust the wrapper width or the overlay's `left` offset to suit your theme; no JavaScript change is needed.

# Contact &amp; Communication

## Working / Testing Developer Example:

**TYPO3 11:** https://t11.baukasten-typo3.de/ <br />
**TYPO3 12:** https://t12.baukasten-typo3.de/ <br />
**TYPO3 13:** https://t13.baukasten-typo3.de/ <br />
**TYPO3 14:** https://t14.baukasten-typo3.de/

## GIT

We are on github:<br />
https://github.com/ingeniumdesign/indexed_search_autocomplete/


## Agency

INGENIUMDESIGN<br />
TYPO3 - Agentur<br />
65510 Idstein<br />
<br />
https://www.ingeniumdesign.de/ <br />
info@ingeniumdesign.de

## Donate

Amazon: https://www.amazon.de/hz/wishlist/ls/13RT2BFNRP05 <br />
PayPay: www.paypal.me/INGENIUMDESIGN/

### Sponsoring

https://www.ingeniumdesign.de/ - INGENIUMDESIGN<br />
https://www.agenturamwasser.ch/ - Agentur am Wasser GmbH<br />
https://www.baukasten-typo3.de/ - INGENIUMDESIGN<br />
https://www.smallprime.ch/ - Agentur am Wasser GmbH<br />
https://www.takeoffmedia.de/ - Takeoff-Media GmbH<br />
https://ead.darmstadt.de/ - Eigenbetrieb für kommunale Aufgaben und Dienstleistungen (EAD)<br />
https://www.easy-sprachreisen.de/ - Sebastian Ernst & Petra Wagner GbR<br />


## Downloads

TYPO3 TER: https://extensions.typo3.org/extension/indexed_search_autocomplete <br />
Composer: https://packagist.org/packages/id/indexed-search-autocomplete

## Used by

We are searching for Live-Examples and for Sponsoring for the TYPO3 indexed_search Autocomplete Extension.<br />
Please be so kind to send us an E-Mail if you're using it. Thanks!

**Links/References:**

https://www.ingeniumdesign.de/ - by INGENIUMDESIGN<br />
https://www.baukasten-typo3.de/ - by INGENIUMDESIGN<br />
https://www.takeoffmedia.de/ - by INGENIUMDESIGN<br />
https://ead.darmstadt.de/ - by INGENIUMDESIGN<br />
https://www.easy-sprachreisen.de/ - by INGENIUMDESIGN

[1]: https://packagist.org/packages/id/indexed-search-autocomplete
[2]: https://extensions.typo3.org/extension/indexed_search_autocomplete
