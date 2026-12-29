# Known limitations

## Platform compliance

- Automated Google Maps scraping may violate Google's terms; browser-automated WhatsApp Web messaging and Instagram DMs may violate those platforms' terms and can lead to account/number restrictions or bans. The built-in human-like delays and daily caps **reduce** risk but do not eliminate it. Official routes (Google Places API, WhatsApp Business API, Instagram Messaging API) require platform keys/reviews and are not included in this build.
- Wikidata's commercial signal is weak (many results are administrative entities rather than businesses).

## Scope and operation

- SQLite targets a single machine: no multi-tenancy and no multi-device sync in this build.
- The Streamlit UI serves one desktop user session; it is not a public web server.
- The API binds to localhost by default; exposing it to a network is the operator's responsibility.
- Local TF-IDF classification is heuristic and approximate, not a large trained model.

## Not proven with a real account (stated honestly)

- Real WhatsApp / Instagram / email sending — requires the buyer's own accounts.
- Official Meta integration with a real developer app.
- Everything above is documented as ready-to-configure paths, with no untested live-send success claimed.
