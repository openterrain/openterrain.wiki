## SRTM 30m 
Metadata Reference: [https://lta.cr.usgs.gov/SRTM1Arc](https://lta.cr.usgs.gov/SRTM1Arc)

### Dependencies
The data is currently hosted on an AWS S3 bucket. You access it you will probably want to install the [AWS Command Line Interface tools](https://aws.amazon.com/cli/). 

- This can be done with [homebrew](http://brew.sh/) via `brew install awscli` 

- or with Python's Package Index via `pip install cli`.

**Note:** You may need to configure the AWS CLI tools with an access token, but the open terrain s3 buckets are configured to allow open access.

### Searching 
After installing `awscli` you can use the `aws ls` command with the `grep` command to search for raster tiles like so:

```
aws s3 ls s3://srtm-30.openterrain.org/source/ | grep -i "n36_w119"
```

Change "n36_w119" to your desired lat lon coordinates (these coordinates refer to the Northwest corner of the raster).

### Downloading
To download a specific raster do the following:

```
aws s3 cp "s3://srtm-30.openterrain.org/source/N36_W119_1arc_v3_bil.zip /destination/dir/"
```

**Note:** Some of the file names contain uppercase characters while other contain lower case characters. This is why you should use the `-i` switch when searching with grep to find the correct file name to download. 