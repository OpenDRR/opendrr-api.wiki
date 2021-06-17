## Getting started: Configure AWS credential environment variables for use in other GitHub Actions

* [aws-actions/configure-aws-credentials: Configure AWS credential environment variables for use in other GitHub Actions.](https://github.com/aws-actions/configure-aws-credentials)
* [AWS Developer Forums: Possible to sync a single file with aws ...](https://forums.aws.amazon.com/thread.jspa?threadID=151139)
* [sync — AWS CLI 1.19.96 Command Reference](https://docs.aws.amazon.com/cli/latest/reference/s3/sync.html)

## Bucket policy

* [Bucket policy examples - Amazon Simple Storage Service](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-bucket-policies.html)
* [An easier way to control access to AWS resources by using the AWS organization of IAM principals | AWS Security Blog](https://aws.amazon.com/blogs/security/control-access-to-aws-resources-by-using-the-aws-organization-of-iam-principals/)

### Owner access: `bucket-owner-full-control`

* [Resolve 403 errors from S3 objects uploaded by other accounts](https://aws.amazon.com/premiumsupport/knowledge-center/s3-bucket-owner-access/)
* [Controlling ownership of uploaded objects using S3 Object Ownership - Amazon Simple Storage Service](https://docs.aws.amazon.com/AmazonS3/latest/userguide/about-object-ownership.html)

### Miscellaneous links

* InventoryAndAnalyticsExamplePolicy (See `dlemieux1` for example)
* [Example walkthroughs: Managing access to your Amazon S3 resources - Amazon Simple Storage Service](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-walkthroughs-managing-access.html)

## IAM

* Make sure `s3:PutObjectAcl` is included in the IAM policy.  This does not need to be defined in the Bucket policy.

* [Troubleshooting IAM policies - AWS Identity and Access Management](https://docs.aws.amazon.com/IAM/latest/UserGuide/troubleshoot_policies.html)
* [Permissions boundaries for IAM entities - AWS Identity and Access Management](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html?icmpid=docs_iam_console)


## Pricing

* [Amazon S3 Simple Storage Service Pricing - Amazon Web Services](https://aws.amazon.com/s3/pricing/)

### Cost-saving opportunities?

* [with S3 intelligent tiers why we need life cycle policies? to retire yes we may need but tiers can be automatically managed with S3 intelligent tier - Course: AWS Certified Solutions Architect Associate SAA-C02](https://acloud.guru/forums/aws-csa-2019/discussion/-LduPJO_xzZ6TCO5aoqT/with%20S3%20intelligent%20tiers%20why%20we%20need%20life%20cycle%20policies%3F%20%20to%20retire%20yes%20we%20may%20need%20but%20tiers%20can%20be%20automatically%20managed%20with%20S3%20intelligent%20tier)

## Verify checksum

Amazon's official method: [Check the integrity of an object uploaded to Amazon S3](https://aws.amazon.com/premiumsupport/knowledge-center/data-integrity-s3/) which verifies the object's integrity during the upload with the use of the low-level `aws s3api put-object` command.

But I want to use `aws s3 sync`.

### Get the ETag:

Can be fetched by using [ListObjectsV2 - Amazon Simple Storage Service](https://docs.aws.amazon.com/AmazonS3/latest/API/API_ListObjectsV2.html):

```bash
$ aws s3api list-objects-v2 --bucket opendrr-api-prebuilt-cache-1 --profile opendrr-api-s3-reader
```

which returns the following JSON:
```json
{
    "Contents": [
        {
            "Key": "boundaries/opendrr-boundaries.sql",
            "LastModified": "2021-06-17T06:05:14+00:00",
            "ETag": "\"20b8d16a40cbe5daf6f4d5dfd051840b-131\"",
            "Size": 1098382563,
            "StorageClass": "STANDARD"
        }
    ]
}
```

To extract ETag from this JSON output with `jq`:

```bash
$ aws s3api list-objects-v2 --bucket opendrr-api-prebuilt-cache-1 --profile opendrr-api-s3-reader \
    | jq -r '.Contents[] | select(.Key == "boundaries/opendrr-boundaries.sql").ETag'
"20b8d16a40cbe5daf6f4d5dfd051840b-131"
```

### Calculate MD5 checksum

s3etag.sh: [A Bash script to compute ETag values for S3 multipart uploads on OS X](https://gist.github.com/emersonf/7413337#gistcomment-3244707) by @emersonf in Nov 2013, and revised for Linux by @skchronicles for Linux in Apr 2020.  This works AWESOME!
```bash
$ ./s3etag.sh 
Usage: ./s3etag.sh file partSizeInMb
$ ./s3etag.sh opendrr-boundaries.sql 8
opendrr-boundaries.sql	20b8d16a40cbe5daf6f4d5dfd051840b-131
```

The s3etag.sh gist was referenced by a recent post (May 2020) [How to get the md5sum of a file on Amazon's S3 - Stack Overflow](https://stackoverflow.com/questions/1775816/how-to-get-the-md5sum-of-a-file-on-amazons-s3)

[All about AWS S3 ETags - Teppen.io](https://teppen.io/2018/06/23/aws_s3_etags/) is another great write-up, but for some reasons, its Python implementation, [Calculating the S3 ETag for a local file - Teppen.io](https://teppen.io/2018/10/23/aws_s3_verify_etags/), returns wrong checksum result for the file I tested.


## Miscellaneous links

* [Amazon S3 actions - Amazon Simple Storage Service](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-with-s3-actions.html)
* [Troubleshoot issues copying an object between S3 buckets](https://aws.amazon.com/premiumsupport/knowledge-center/s3-troubleshoot-copy-between-buckets/)