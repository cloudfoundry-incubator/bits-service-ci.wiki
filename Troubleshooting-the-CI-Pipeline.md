# Troubleshooting the CI Pipeline

## Internal Server Error from BOSH when deploying or uploading releases

See https://github.com/cloudfoundry/bosh/issues/337

* [Log into AWS BOSH director](bosh-interaction-with-AWS)

* Free space on the director:
    
  `bosh cleanup`

* If director's `/var/vcap/store/` is already too full to do a cleanup:
    ```console
    # bosh cleanup
    Acting as user 'user-6d38d1H' on 'bosh-bbl-env-nipigon-2016-11-21T19:02Z'
    HTTP 500:
    ```

    Log into the director VM, move one of the blobstore storage folders from `/var/vcap/store/blobstore/store/` to another volume, symlink it back in its place and run `bosh cleanup`. When it finishes, move the folder back to its original location.

## Integration tests in AWS environments

* [ssh into AWS BOSH director](bosh-interaction-with-AWS). 

* Select the `acceptance_tests` instance.

* Tail CATs logs:

  ```
  tail -f /var/vcap/sys/logs/acceptance_tests/acceptance_tests.log
  ```

## When migration-bosh1 (S3) fails
> Error fetching director status: Director HTTP 504command `bosh -n --color -t https://10.155.171.3 status --uuid` failed!

#### Symptoms: 
bosh, ssh and everything else timeouts.

#### Solution:
1. ssh into Bosh1 VM in Softlayer
1. `cd workspace/bosh-lite`
1. `vagrant reload`
1. When bosh comes to its senses: `bosh cck`
1. If there are any errand VMs left afterwards which cause trouble, find their CIDs with `bosh vms --details` and delete them one by one with `bosh delete vm <vm_cid>`. 

## Run bits-service-migration-tests

  ```
  # setup
  export GOPATH=~/workspace/bits-service-release
  export PATH=$PATH:$GOPATH/bin
  export CONFIG=../integration_config.json

  # clone the repo and run scripts/update if necessary
  cd ~/workspace/bits-service-release/preparation 

  # run tests
  ginkgo
  ```

## Deleting all jobs/VMs

Deleting a deployment in bosh-lite often makes trouble. It's easier to just redeploy with an empty set of jobs.

```
bosh download deployment /tmp/manifest.yml
bosh deployment /tmp/manifest.yml

## Use editor to replace content of jobs with an empty array
bosh deploy --no-redact # bosh will remove all VMs

## undo changes from above
bosh deploy --no-redact
# bosh will create all VMs
```

## Set baremetal bosh-lite as target on local dev machine

```
ssh root@10.155.248.181 -L 25555:192.168.50.4:25555
```

In a second terminal

```
bosh target localhost:25555
```

## Almost all Diego CATs fail

It's possible the CI pipeline picked up a Diego release (latest) that is not compatible with the cf-release (latest). In that case, the quickfix is to disable the corresponding diego release on https://flintstone.ci.cf-app.com/pipelines/bits-service/resources/diego-release-tarball. Then, manually make a deployment that uses the correct release, then delete the wrong release with `bosh delete release <the release>.

## Troubleshooting nginx

Use `error_log /path/to/log debug;` as documented [here](http://nginx.org/en/docs/debugging_log.html).
