aws-extender-extended is based on the checks from two plugins: AWS Security Checks and aws-extender. Here are two lists of the checks performed by both.

## AWS Security Checks

| Active |
| ------ |
| S3 buckets in use |
| S3 buckets unauthenticated read |
| S3 buckets unauthenticated write |
| S3 buckets authenticated read |
| S3 buckets authenticated write |
| AWS secrets accessible via metadata |

| Passive |
| ------- |
| AWS secrets returned in response |

## aws-extender

All these checks are nominally passive (under Burp's classification system).

| S3 |
| -- |
| GetBucketACL |
| GetBucketCORS |
| GetLifecycleConfiguration |
| GetBucketNotification |
| GetBucketPolicy |
| GetBucketTagging |
| GetBucketWebsite |
| ListMultipartUploadParts |
| ListBucket |
| PutBucketCORS |
| PutLifecycleConfiguration |
| PutBucketLogging |
| PutBucketNotification |
| PutBucketTagging |
| PutBucketWebsite |
| PutObject |
| PutBucketACL |
| PutBucketPolicy |

| GS |
| -- |
| READ |
| WRITE |
| FULL_CONTROL |
| GetIamPolicy |

| Azure |
| ----- |
| Full public read access |
| Public read access for blobs only |

| Others |
| ------ |
| CheckTimestamp |
| IdentifyIdentityPools |