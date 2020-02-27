# Inventory Upgrade
We are tracking the Epic of this upgrade [here](https://github.com/GSA/datagov-deploy/issues/993).

## Added/changed features
Below is a list of considerations of added features to Inventory from base CKAN to consider when moving to a CKAN2.8 version.

| Title | Description | Link | Schema Change? |
| ----- | ----------- | ---- | -------------- |
| Organization search improvements | Done by Aaron, improve search and make more consistent | [link](https://github.com/GSA/ckan/commit/f3748545edc3d0b3094fd0ee564cd26733cade1c#diff-379752379d1d722bcb76beff6e0ebef8) | No |
| Styling | Updated styling, may only have to do with catalog | [link](https://github.com/GSA/ckan/commit/352a8fe7313a90d014f7b1d9d9a4281797b23932#diff-6164339aae214b72f44b0e373c787dd1) | No |
| Translation Files | Added in 2015, believe could be added outside of CKAN core (into an extension) | [link](https://github.com/GSA/ckan/tree/datagov/ckan/public/base/i18n) | No |
| Force dataset in organization |  | [link](https://github.com/GSA/ckan/commit/52e266df4a6adccca17af436c102a98be82edc27#diff-e7fbe262656534a41f592186aca04b5d) | No |
| User removal test |  | [link](https://github.com/GSA/ckan/commit/2eb002b13cf0fe0acbf391eff8dcdfe6064e74b0#diff-773116057fdf100b3da4a17d2c0abf9e) | No |

No schema changes noted, very light level of improvements/fixes done. Most commits are back-merges from CKAN2.5 upgrades/improvements. Would suggest moving forward with testing of inventory on CKAN 2.8

## CKAN 2.8 installation

Find the current working version of Inventory with CKAN 2.8 [here](https://github.com/GSA/inventory-app/tree/779d43f1ea63d9d6b18eee1460158a8a22fb2d97).

## CKAN extension integration (necessary for inventory)

| Extension Name | Current Status | Current Branch | Known Blockers (if any) |
| -------------- | -------------- | -------------- | ----------------------- |
|   usmetadata   |  Unsuccessful  | [here](https://github.com/GSA/inventory-app/tree/usmetadata_ext)|   "[redirect](https://github.com/GSA/USMetadata/blob/master/ckanext/usmetadata/plugin.py)" is no longer a function in the [ckan base library](https://github.com/ckan/ckan/blob/master/ckan/lib/base.py) that was called in the script.      |
|     datajson   |     Successful |    Merging to CKAN 2.8 branch        |         None                 |
|     datastore  |     Successful |       Merging to CKAN 2.8 branch     |         None                 |
|     datapusher |                |                |                          |
|     googleanalyticsbase |      Successful(ish)  |     [here](https://github.com/GSA/inventory-app/tree/googleanalytics_base)           |           Are there supposed to be id's set? See [documentation](https://github.com/GSA/ckanext-googleanalyticsbasic)               |
 
## Inventory 2.8 deployment

## Inventory 2.8 production data load

## Automatic extension integration testing setup

