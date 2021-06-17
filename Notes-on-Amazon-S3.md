
* [GetObject - Amazon Simple Storage Service](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetObject.html)
* [Calculating the S3 ETag for a local file - Teppen.io](https://teppen.io/2018/10/23/aws_s3_verify_etags/)
* [Create New Page · OpenDRR/opendrr-api Wiki](https://github.com/OpenDRR/opendrr-api/wiki/_new)

## Verify checksum

### Get the ETag:

```
$ aws s3api list-objects-v2 --bucket opendrr-api-prebuilt-cache-1 --profile opendrr-api-s3-reader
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

* [ListObjectsV2 - Amazon Simple Storage Service](https://docs.aws.amazon.com/AmazonS3/latest/API/API_ListObjectsV2.html)

### Calculate MD5 checksum
* [All about AWS S3 ETags - Teppen.io](https://teppen.io/2018/06/23/aws_s3_etags/)
* [amazon web services - AWS S3 - Etag Sha256 instead of Md5 - Stack Overflow](https://stackoverflow.com/questions/44107504/aws-s3-etag-sha256-instead-of-md5)