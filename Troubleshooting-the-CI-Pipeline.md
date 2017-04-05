# Internal Server Error from BOSH when deploying or uploading releases

See https://github.com/cloudfoundry/bosh/issues/337

* [Log into AWS BOSH director](bosh-interaction-with-AWS)

* Free space on the director:
    
  `bosh cleanup`

# Integration tests in AWS environments:

* Login with `bosh target https://bosh.bits.cf-app.com:25555`. User and password in LastPass in `ci config`.

* Tail CATs logs:

  ```
  bosh ssh --gateway_user vcap --gateway_identity_file ~/.ssh/id_rsa_bosh --gateway_host bosh.bits.cf-app.com
  # Select acceptance_tests
  tail -f /var/vcap/sys/logs/acceptance_tests/acceptance_tests.log
  ```

# Run bits-service-migration-tests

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

# Deleting all jobs/VMs

Deleting a deployment in bosh-lite often makes trouble. It's easier to just redeploy with an empty set of jobs.

```
bosh download deployment /tmp/manifest.yml
bosh deployment /tmp/manifest.yml

# Use editor to replace content of jobs with an empty array
bosh deploy --no-redact # bosh will remove all VMs

# undo changes from above
bosh deploy --no-redact
# bosh will create all VMs
```

# Set baremetal bosh-lite as target on local dev machine

```
ssh root@10.155.248.181 -L 25555:192.168.50.4:25555
```

In a second terminal

```
bosh target localhost:25555
```

# Almost all Diego CATs fail

It's possible the CI pipeline picked up a Diego release (latest) that is not compatible with the cf-release (latest). In that case, the quickfix is to disable the corresponding diego release on https://flintstone.ci.cf-app.com/pipelines/bits-service/resources/diego-release-tarball. Then, manually make a deployment that uses the correct release, then delete the wrong release with `bosh delete release <the release>.

# Troubleshooting nginx

Use `error_log /path/to/log debug;` as documented [here](http://nginx.org/en/docs/debugging_log.html).
