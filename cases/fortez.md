[← Karol Wyszczelski](../README.md)

# FORTEZ

I built a trailer catalogue for a dealer whose customers often know what they need to carry before they know which trailer to look for. The catalogue takes them from load dimensions and weight to a shortlist, a side-by-side comparison and an enquiry that identifies the exact model.

## One catalogue, several views

I used a JSON catalogue as the source for model codes, internal bed dimensions, payload, gross vehicle weight, series and publication status. A Node.js build validates the records and generates static HTML for the product and category pages, catalogue tables and enquiry options, plus a smaller JavaScript data file for the interactive views. The catalogue keeps payload and gross vehicle weight in separate fields because the finder needs the weight of the cargo the trailer can carry.

The site uses HTML and CSS for the catalogue and vanilla JavaScript for the finder, comparison and model selection. Generating the pages before deployment let me keep the existing static hosting setup and PHP enquiry handler. Product pages and form options are built from the same data, so a specification or model name can be changed in one place. The build also has an explicit gate for producing a standalone product page when a record has enough verified information to publish.

## From load to model code

In the published example, a 200 × 120 cm load weighing 560 kg narrows the home, garden and renovation category from 29 listings to three. The Rustik 210 (GN213) has a 210 cm bed and a 581 kg payload. The Rustik 263 (GN158) has a longer 263 cm bed and a 554 kg payload. It has room for the load but falls 6 kg short on payload. This is the decision the comparison makes visible.

The product page passes GN213 to the enquiry via a URL parameter. JavaScript selects the matching model from the form options and the enquiry carries that identifier forward. The same code appears in the product view and the form summary, giving the dealer an unambiguous reference even when model names are similar.

## Evidence

I checked the English walkthrough and the public enquiry in a signed-out browser. The walkthrough shows the finder result, the comparison and an unsent enquiry summary. The linked form opened with GN213 already selected.

[See the finder, comparison and enquiry](https://www.customstudio.pl/en/case-study/fortez) · [Compare GN213 and GN158](https://fortez-przyczepy.pl/porownaj.html?models=GN213%2CGN158) · [Open the pre-filled form in Polish](https://fortez-przyczepy.pl/?model=GN213#kontakt)
