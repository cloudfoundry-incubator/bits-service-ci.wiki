# Login

```
bosh target https://bosh.bits.cf-app.com:25555 aws
```

User name and password can be found in LastPass as `ci config`.

# `bosh ssh`

SSH connections to bosh-managed VMs need to go through the director as `gateway_host`.

* As a one-off, the following line will do for BOSH CLI v1:

  ```
  bosh ssh --gateway_user vcap --gateway_identity_file ~/.ssh/flintstone-aws.pem --gateway_host bosh.bits.cf-app.com
  ```

  This assumes that the private key (stored in Lastpass as "**Flintstone BOSH-MICRO AWS**") is saved as `~/.ssh/flintstone-aws.pem`.

* For BOSH CLI v2 (see http://bosh.io/docs/cli-tunnel.html):

  ```
  ssh -4 -D 5000 -fNC jumpbox@bosh.bits.cf-app.com -i ~/.ssh/flintstone-aws.pem
  export BOSH_ALL_PROXY=socks5://localhost:5000
  bosh -e aws -d cf ssh <instance-name>/<id>
  ```

* If you interact with the AWS director more often, the following entry in `~/.ssh/config` is useful:

  ```
  Host flintstone.aws
    User vcap
    HostName bosh.bits.cf-app.com
    IdentityFile ~/.ssh/flintstone-aws.pem
  ```

  It reduces the command to `bosh ssh --gateway_host flintstone.aws`.

# Setting the deployment

Your local box usually does not have the deployment manifest. The simplest way is to download it and specify it using `-d`, e.g.:

```
bosh download manifest cf2 > manifests/cf2.yml
bosh -d manifests/cf2.yml ssh --gateway_host flintstone.aws
```
