In order to standardize our approach to reviewing logs, we need to note what errors/warnings are acceptable and what are unexpected and need to be investigated. The following is a living document of ongoing updates to this process.

Quick note on how to start: go to https://one.newrelic.com/logger (login if necessary).

If you want to search for a string (like error), just type in the filter "error". If you want to exclude something, use `-`: `-"IgnoreError". For more details, see https://docs.newrelic.com/docs/logs/ui-data/query-syntax-logs/.

In general, there are some useful additions

## Catalog-web
In order to investigate catalog web logs, the current query is:
`-"pydistutils\.cfg" -"Not enough segments" -"subprocess-exited-with-error" -"rdflib.serializer.Serializer" -"json-ld" -KeyError -"Dataset search error" -"User  not authorized" -"cannot contain NUL" -"org.apache.solr.search.SyntaxError" -"Group search error" -"MonkeyPatchWarning" -transform_to_html -"DEBUG \[" -"INFO  \[" "ERROR" "prod.catalog-web"`

Current "OK" or "expected" error list (some of these may be triaged, fixed, and tickets created for them in the future):

### Catalog errors

- 2022-08-26 16:02:13,040 ERROR [ckan.views.group] Group search error: ('Invalid "sort" parameter',)
- /home/vcap/deps/1/python/lib/python3.7/site-packages/gunicorn/workers/ggevent.py:38: MonkeyPatchWarning: Monkey-patching ssl after ssl has already been imported may lead to errors, including RecursionError on Python 3.6. It may also silently lead to incorrect behaviour on Python 3.7. Please monkey-patch earlier. See https://github.com/gevent/gevent/issues/1016. Modules that had direct imports (NOT patched)
- AttributeError: module 'ckanext.spatial.util' has no attribute 'transform_to_html'
- 2022-08-26 15:55:09,602 ERROR [ckan.views.dataset] Dataset search error: ('SOLR returned an error running query: {\'facet.field\': [\'groups\', \'vocab_category_all\', \'metadata_type\', \'tags\', \'res_format\', \'organization_type\', \'organization\', \'publisher\', \'bureauCode\'], \'fq\': [\'organization_type:"Federal Government" 9YQ3=1ZJY([!+!]) 6Do="" -collection_package_id:["" TO *] -dataset_type:harvest\', \'+site_id:"datagov_catalog"\', \'+state:active\', \'+permission_labels:("public")\'], \'q\': \'*:*\', \'rows\': 21, \'start\': 0, \'df\': \'text\', \'sort\': \'views_recent desc\', \'fl\': \'id validated_data_dict\', \'facet\': \'true\', \'facet.limit\': \'50\', \'facet.mincount\': 1, \'wt\': \'json\', \'q.op\': \'AND\'} Error: SolrError(\'Solr responded with an error (HTTP 400): [Reason: org.apache.solr.search.SyntaxError: Cannot parse \\\'organization_type:"Federal Government" 9YQ3=1ZJY([!+!]) 6Do="" -collection_package_id:["" TO *] -dataset_type:harvest\\\': Encountered " "]" "] "" at line 1, column 53.\\nWas expecting:\\n    "TO" ...\\n    ]\')',)
- ValueError: A string literal cannot contain NUL (0x00) characters.
- 2022-08-26 15:32:42,146 ERROR [ckan.config.middleware.flask_app] User  not authorized to read package ed026d91-dace-4b18-bd78-41b490c4c8ac
- 2022-08-26 15:25:32,657 ERROR [ckan.views.dataset] Dataset search error: ('Wrong bounding box provided',)
- KeyError: ('xml"952712@', <class 'rdflib.serializer.Serializer'>)
- 2022-08-26 14:31:53,988 ERROR [ckan.config.middleware.flask_app] No plugin registered for (xml;901727@, <class 'rdflib.serializer.Serializer'>)
- 2022-08-26 14:17:21,596 ERROR [ckan.config.middleware.flask_app] No plugin registered for (json-ld, <class 'rdflib.serializer.Serializer'>)
- 2022-08-26 18:56:09,108 ERROR [ckan.config.middleware.flask_app]
- 2022-08-23 17:42:26,380 ERROR [ckan.lib.api_token] Cannot decode JWT token: Not enough segments

### Cloud.gov/CloudFront errors
- <11>1 2022-08-25T15:55:25.935781+00:00 gsa-datagov.prod.catalog-web cf731d26-fa01-4e9d-827f-591218847b80 [STG/0] - [tags@47450 deployment="cf-production" index="e49592cc-346d-4fd2-b553-bd659bffafef" instance_id="0" ip="10.10.2.6" job="diego-cell" origin="rep" source_id="cf731d26-fa01-4e9d-827f-591218847b80" source_type="STG"]        error: subprocess-exited-with-error
- <11>1 2022-08-22T22:34:01.786976+00:00 gsa-datagov.staging.catalog-web c7bcca7a-fb54-40de-904b-293c57155e10 [STG/0] - [tags@47450 deployment="cf-production" index="e49592cc-346d-4fd2-b553-bd659bffafef" instance_id="0" ip="10.10.2.6" job="diego-cell" origin="rep" source_id="c7bcca7a-fb54-40de-904b-293c57155e10" source_type="STG"]                error: error in /home/vcap/.pydistutils.cfg: command 'develop' has no such option 'allows_hosts'
- <14>1 2022-08-24T05:32:05.442559+00:00 gsa-datagov.prod.catalog-web cf731d26-fa01-4e9d-827f-591218847b80 [APP/PROC/WEB/3] - [tags@47450 app_id="cf731d26-fa01-4e9d-827f-591218847b80" app_name="catalog-web" deployment="cf-production" index="fca078c1-c655-4d4e-8dde-001c634c490b" instance_id="3" ip="10.10.1.27" job="diego-cell" organization_id="90047c5d-337f-4802-bd48-2149a4265040" organization_name="gsa-datagov" origin="rep" process_id="5da84c00-36b6-4993-83fe-d32cacb3a764" process_instance_id="c88e7438-3156-4526-7b1e-3d64" process_type="web" source_id="cf731d26-fa01-4e9d-827f-591218847b80" source_type="APP/PROC/WEB" space_id="acbabadb-2604-4736-81f7-01288b0371c6" space_name="prod"] ValueError: invalid literal for int() with base 10: '0ram<!--esi-->sexy<!--lol-->wow'