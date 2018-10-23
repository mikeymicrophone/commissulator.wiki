Commissulator uses S3 to store some images of paperwork and some cookies.

IAM identities are used to provide credentials for AWS.  Contributors can request credentials that will give them access to a bucket, or any other Amazon account can be used.  Credentials are distributed using encryption with the rails-env-credentials gem.