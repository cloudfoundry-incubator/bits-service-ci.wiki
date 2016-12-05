
Internal Server Error from BOSH when deploying or uploading releases
---------------------------------------------------------------------

See https://github.com/cloudfoundry/bosh/issues/337

Log into AWS BOSH director:

    ssh vcap@bosh.bits.cf-app.com -i id_rsa_bosh

Contents of `~/.ssh/id_rsa_bosh` is in Lastpass' "Flintstone BOSH-MICRO AWS" site.

To free space on the director:
    
    bosh cleanup

Integration tests in AWS environments:
---------------------------------------

Login:

    bosh target https://bosh.bits.cf-app.com:25555

user and password in LastPass in `ci config`

Tail CATs logs:

    bosh ssh --gateway_user vcap --gateway_identity_file ~/.ssh/id_rsa_bosh --gateway_host bosh.bits.cf-app.com

Contents of `~/.ssh/id_rsa_bosh` is in Lastpass' "Flintstone BOSH-MICRO AWS" site.

Select acceptance_tests. Then:

    tail -f /var/vcap/sys/logs/acceptance_tests/acceptance_tests.log


Bosh lite envs:
---------------

log in:

    ssh flintstone.bosh-lite
    bosh ssh
    select VM to log into


Run bits-service-migration-tests
---------------------------------

On flintstone.bosh-lite

    # setup
    export GOPATH=~/workspace/bits-service-release
    export PATH=$PATH:$GOPATH/bin
    export CONFIG=../integration_config.json


    # run tests
    cd ~/workspace/bits-service-release/preparation # (clone it and run scripts/update if necessary)
    ginkgo

Deleting all jobs/VMs
----------------------

Deleting a deployment in bosh-lite often makes trouble. It's easier to just redeploy with an empty set of jobs.

    bosh download deployment /tmp/manifest.yml
    bosh deployment /tmp/manifest.yml

    # Use editor to replace content of jobs with an empty array
    bosh deploy --no-redact # bosh will remove all VMs

    # undo changes from above
    bosh deploy --no-redact
    # bosh will create all VMs

Set baremetal bosh-lite as target on local dev machine
------------------------------------------------------

    ssh root@10.155.248.181 -L 25555:192.168.50.4:25555

In a second terminal

    bosh target localhost:25555

Almost all Diego CATs fail
---------------------------

It's possible the CI pipeline picked up a diego release (latest) that is not compatible with the cf-release (latest). In that case, the quickfix is to disable the corresponding diego release on https://flintstone.ci.cf-app.com/pipelines/bits-service/resources/diego-release-tarball. Then, manually make a deployment that uses the correct release, then delete the wrong release with `bosh delete release <the release>.

Troubleshooting nginx
---------------------

Use `error_log /path/to/log debug;` as document [here](http://nginx.org/en/docs/debugging_log.html).
