(TODO)

Related to:
* `fetch_csv`, `fetch_csv_xz` and `fetch_csv_lfs` in python/add_data.sh
* [Issue #91: Create XZ-compressed Git repos and download from them](https://github.com/OpenDRR/opendrr-api/issues/91)

fetch_csv_xz:
* Non-LFS files; large blog that is stored within the git repo.
* Use GitHub API not to fetch the file but the directory instead to get the `download_url` link
* FIXME https://raw.githubusercontent.com/userName/repository/master/file.mp4

fetch_csv_lfs:
* FIXME: https://media.githubusercontent.com/media/RepoName/RepoHash/path/filename.ext?token=...

Can we use directory listing instead for fetch_csv_lfs also?  In case some repos have some *.csv files on Git LFS and some in repo.

## References:

* ["File too large" error from github · Issue #1 · simonw/irma-scrapers](https://github.com/simonw/irma-scrapers/issues/1)

```json
{
    "message": "This API returns blobs up to 1 MB in size. The requested blob is too large to fetch via the API, but you can use the Git Data API to request blobs up to 100 MB in size.",
    "errors": [
        {
            "resource": "Blob",
            "field": "data",
            "code": "too_large"
        }
    ],
    "documentation_url": "https://developer.github.com/v3/repos/contents/#get-contents"
}
```