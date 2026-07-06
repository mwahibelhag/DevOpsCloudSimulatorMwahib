**First**, to run the Local Stack container with the specified version:

docker run -d --name localstack -p 4566:4566 -p 4510-4559:4510-4559 localstack/localstack:3.6.0



**Second**, to set the default region for AWS:

AWS configure set default.region us-east-1



**Third**, to set the environment variable for the endpoint on your system:

export AWS\_ENDPOINT\_URL=http://localhost:4566



**Fourth**, to create the new bucket on S3:

AWS s3api create-bucket --bucket my-local-bucket



**Fifth**, to verify its existence in the list of buckets:

AWS s3api list-buckets

