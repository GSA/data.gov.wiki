Data.gov uses ingress and egress proxies for a variety of reasons; traffic control, security compliance, etc. 

## Ingress

TDB

## Egress

Egress proxying is achieved by [Caddy](https://caddyserver.com/) servers running in each Cloud Foundry egress space (e.g., `development-egress`) named `egress-proxy-gsa-datagov-<SPACE>`. See [GSA/cg-egress-proxy](https://github.com/GSA/cg-egress-proxy) for implementation details. 

In short, however, application egress is routed by a [network policy](https://docs.cloudfoundry.org/devguide/deploy-apps/cf-networking.html#create-policies) to an egress proxy app. Then, egress is either allowed or denied by domain in the ACL files, with all other domains being `DENY ALL`. Public egress is restricted by [security group](https://docs.cloudfoundry.org/concepts/asg.html) (though, at the time of writing, this is not enabled).

### Issues

#### S3 Buckets

TDB

#### Restarts

There is an issue somewhere in the [generation of new certs](https://github.com/GSA/cg-egress-proxy/blob/main/proxy/start.sh) that causes the certs to expire. The certs are valid on a fresh egress restart, so to get around this issue there is a [`restart` Github Action](https://github.com/GSA/data.gov/actions/workflows/restart.yml) ([code](https://github.com/GSA/data.gov/blob/master/.github/workflows/restart.yml)) that should run every night to restart the egress proxy apps. Note also that `workflow_dispatch` is set on the action which allows the `restart` to be run manually using the **Run Workflow** button: 
<img width="873" alt="image" src="https://user-images.githubusercontent.com/91547795/167900151-7740ac50-b89e-4c8a-ac1b-666a9200c514.png">

## Help! Something is broken!

TDB