This is a mapping of data page URLs to openFEC-web-app templates.  
`.html` templates use the [Jinja](http://jinja.pocoo.org/) templating engine.  
`.hbs` are [Handlebars.js](http://handlebarsjs.com/) templates.
  
--

/data - `templates/landing.html`  

/data/advanced - `templates/advanced.html`  

--

**Campaign finance datatables**  
/data/candidates/(candidate) - `templates/candidates-single.html`, `templates/partials/candidate/*`  
/data/committees/(committee)  - `templates/committees-single.html`, `templates/partials/committee/*`  
/data/receipts/*  
/data/disbursements  
/data/filings  
/data/independent-expenditures  
/data/electioneering-communications  
/data/communication-costs  
/data/reports/*  

The main templates for datatables are:  
Filters - `templates/partials/<slug>-filter.html` _(slug being candidates, receipts, etc)_  
Datatable header - `/static/templates/tables/exportWidget.hbs`  
Datatable - `templates/datatable.html`  

--

/data/elections - `templates/election-lookup.html`  
/data/elections/* - `templates/elections.html`  

/data/raising - `templates/raising-breakdown.html`  
/data/spending - `templates/spending-breakdown.html`  

/data/legal/advisory-opinions/- `templates/legal-advisory-opinions-landing.html`  
/data/legal/enforcement - `templates/legal-enforcement-landing.html`  
/data/legal/statutes - `templates/legal-statutes-landing.html`  

### Finding a template
Templates are defined in both `routes.py` and `views.py`.