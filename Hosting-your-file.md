# **How to host your file**

There are two methods for hosting your file, the easy one and the secure one.

## 1. The easy one
You can use iCloud,OneDrive,Google drive,etc to host your file, the concept is the same, which is to put your file on cloud storage provider, and get the shared link from the provider. Make sure the link to be read only otherwise people would be able to edit your file. This method is the fastest method to share your file but lacks of security, the link can be used many times and be shared anywhere without your consent. **However, security aspect can be ignored if you just trying to get the proof of ownership concept.**

### Sample using iCloud Drive
![icloud drive sharing](https://storage.googleapis.com/fileismoney_metadata/_generic/Screen%20Shot%202022-01-08%20at%2022.52.53.png)

![icloud drive sharing](https://storage.googleapis.com/fileismoney_metadata/_generic/Screen%20Shot%202022-01-08%20at%2022.53.27.png)

## 2. Using Authentication Protocol
By using authentication protocol the links will generated dynamically on each request with a certain amount of validity time. Visit the [Authentication Protocol Page](https://github.com/julianrichie/file.money/wiki/Authentication-Protocol) to view how it works. You may host your file anywhere you want or using a cloud provider like [Google Cloud Storage](https://cloud.google.com/storage) or [Amazon S3](https://aws.amazon.com/s3/?nc2=h_ql_prod_st_s3)