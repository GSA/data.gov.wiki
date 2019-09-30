_Moving this planning document to [Drive](https://docs.google.com/document/d/1VS2qLb8d24Icz7KLJft23KbDQK9WxuBmFbXiIq2etA4/edit#)._

# Roadmap

The Data.gov team conducted a limited evaluation of a possible migration from Wordpress to Jekyll running on federalist.18f.gov from July-August 2019. @jjediny conducted a one time export of WordPress using https://github.com/benbalter/wordpress-to-jekyll-exporter. The repo for the work is currently private but there is no reason it can't be made public - https://github.com/gsa/datagov-wordpress-migration. Minimal cleanup was performed in order to emulate the structure of the Jekyll site from the current live site at https://data.gov. Based on this assessment there is really only one place the server-side processing is leveraged that would need to be replaced if moving to a static site in https://www.data.gov/contact; however WordPress is only being used as a relay to Data.gov CRM upon form submission. Numerous options could be used to replace this functionality including the Data Portfolio's new Touchpoints product and/or a JS implementation that manages the POST to the CRM from the webform. In all the recommendation to migrate site site based on little need for server-side processing, increased security (static site over running servers, offloading user management/access to GitHub workflow, and the frequent need to patch/upgrade Wordpress/PHP/plugins), O&M/Cost (one less thing to manage, server costs, staff time context switching and maintaining the server/software). 

The work needed, however, is not trivial, conducting a word count estimate based on the total file size(s) of the exported content was estimated to be near a million for just the published content on the site (_drafts around the same). This likely does not accurately reflect how much content should be curated as much of the content are copies of twitter posts retweeted at one point for @usdatagov (and are better archived there). The News sections are also filled with reposts of content from past new articles that may only need to be linked to directly. 

**In all, a rough estimate of workload to migrate/update/triage what content to carry over would be ~1 month for a content specialist (1 FTE) or 2-3 months if parttime (0.5 FTE). The work done to inform this estimate did not take this experiment past curating and organizing content, actual site layouts/pages were not created and no updates were performed.** 

## Current Structure 
of Wordpress instance running https://data.gov

1. News
1. Topics
1. Impact
1. Communities
1. Applications
1. Developers
1. Comment
    1. Submit a data story (form for a new `impact story` request to CRM for a Data Story to list on `Impacts` )
    1. Submit a data request (form for new `dataset` that may or may not exist processed by CRM - Request is then tracked for status and specific request routed to agency open data lead ~likely responsible to respond)
    1. Submit a data inquiry (form for a request about a specific  processed by CRM - Request is then tracked for status and specific request routed to agency open data lead ~likely responsible to respond)
1. Documentation
    1. API
    1. Adding Data to Data.gov - how-to adding data guide links, data-harvesting overview, and links to other tools to assist at labs.data.gov/Project Open Data.
    1. developers
    1. Data Management - resources on best practice for data-archiving & dataset-history.
    1. Help
    1. Other Open Data Sites
    1. Open Government
    1. Media Policy
    1. Privacy Policy
    1. Disclaimer

1. _Drafts - All content drafted but not published/public on the site.

## Jekyll Equivalent
> Draft layout created to emulate current WordPress layout
``` yaml
primary_navigation:
  - name: Home
    url: /
  - name: News
    url: /blog/
  - name: Topics
    url: /topics/
  - name: Documentation
    url: /documentation/
    children:
      - name: API
        url: /documentation/api
      - name: Adding Data to Data.gov
        url: /documentation/adding-data # adding data & data-harvesting & labs.data.gov
      - name: developers
        url: /documentation/developers
      - name: Data Management
        url: /documentation/data-management # data-archiving & dataset-history
      - name: Help
        url: /documentation/help
      - name: Project Open Data & Data.json
        url: /documentation/datajson
      - name: Other Open Data Resources
        url: /documentation/open-data  # open-data-sites
      - name: Open Government
        url: /documentation/open-government # open-government
      - name: Media
        url: /documentation/media
      - name: Privacy
        url: /documentation/privacy       
      - name: Disclaimer
        url: /documentation/disclaimer
  - name: About
    href: /about
  - name: Applications
    href: /applications/
  - name: Impact
    href: /impact
  - name: Feedback
    href: /feedback/
  - name: Communities
    href: /communities # communities and topics should be one thing  

secondary_navigation:
  - name: Documentation
    href: /documentation
  - name: About
    href: /about
```    