# AWS Serverless Face Detection Web App

> A complete record of what I built, why I built it, how the pieces
> connect, what went wrong, how I fixed it, and how to reconstruct the
> project later without having to remember everything from scratch.

------------------------------------------------------------------------

# 1. What the hell did I actually build?

I built a small **serverless face-detection application on AWS**.

The application started as an AWS backend experiment:

``` text
Image uploaded to S3
        ↓
S3 event trigger
        ↓
AWS Lambda
        ↓
Amazon Rekognition
        ↓
Face count
        ↓
CloudWatch logs
```

Then I extended the same Lambda so that it could also be called by a web
browser:

``` text
Browser
   ↓
HTML + CSS + JavaScript
   ↓
API Gateway
   ↓
AWS Lambda
   ↓
Amazon Rekognition
   ↓
JSON response
   ↓
Browser
   ↓
"4 face(s) detected"
```

So this project actually contains **two working paths** into the same
backend.

## Path A --- S3-based processing

``` text
User uploads image
        ↓
Amazon S3
        ↓
S3 ObjectCreated event
        ↓
Lambda: FaceRekogFunction
        ↓
Amazon Rekognition DetectFaces
        ↓
CloudWatch
```

## Path B --- Web application

``` text
User selects image in browser
        ↓
JavaScript reads image
        ↓
Image is resized/compressed
        ↓
Image converted to Base64
        ↓
HTTP POST
        ↓
API Gateway
        ↓
Lambda: FaceRekogFunction
        ↓
Amazon Rekognition DetectFaces
        ↓
Lambda returns JSON
        ↓
API Gateway
        ↓
Browser displays face count
```

The important thing is that **I did not build two separate Lambda
functions**.

I extended the existing Lambda so it understands two types of input:

1.  An **S3 event**
2.  An **HTTP request from API Gateway**

------------------------------------------------------------------------

# 2. Final architecture

The final system looks like this:

``` text
                         ┌─────────────────────┐
                         │       Browser       │
                         │                     │
                         │ index.html          │
                         │ HTML/CSS/JavaScript │
                         └──────────┬──────────┘
                                    │
                              HTTP POST
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │     API Gateway     │
                         │                     │
                         │ FaceRekogAPI        │
                         │ POST /detect-faces  │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │       Lambda        │
                         │                     │
                         │ FaceRekogFunction   │
                         └──────────┬──────────┘
                                    │
                           DetectFaces API
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │ Amazon Rekognition  │
                         │                     │
                         │ DetectFaces         │
                         └──────────┬──────────┘
                                    │
                              FaceDetails
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │       Lambda        │
                         │                     │
                         │ len(FaceDetails)    │
                         └──────────┬──────────┘
                                    │
                              JSON response
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │       Browser       │
                         │                     │
                         │ 4 face(s) detected │
                         └─────────────────────┘
```

There is also a separate S3 route:

``` text
                  ┌──────────────────┐
                  │      Amazon S3   │
                  │                  │
                  │ flash-project-   │
                  │ bckt             │
                  └────────┬─────────┘
                           │
                    ObjectCreated
                           │
                           ▼
                  ┌──────────────────┐
                  │      Lambda      │
                  │                  │
                  │ FaceRekogFunction│
                  └────────┬─────────┘
                           │
                           ▼
                  ┌──────────────────┐
                  │   Rekognition    │
                  └────────┬─────────┘
                           │
                           ▼
                  ┌──────────────────┐
                  │   CloudWatch     │
                  │                  │
                  │ Number of faces  │
                  └──────────────────┘
```

------------------------------------------------------------------------

# 3. AWS resources I created

## S3

### Bucket

``` text
flash-project-bckt
```

### Region

``` text
ap-south-1
```

This is the AWS Mumbai region.

The S3 bucket was used as the original image-ingestion mechanism.

------------------------------------------------------------------------

## Lambda

### Function name

``` text
FaceRekogFunction
```

This is the central backend of the project.

Lambda is responsible for:

-   receiving the event/request
-   getting the image
-   sending it to Rekognition
-   counting detected faces
-   logging the result
-   returning a response

------------------------------------------------------------------------

## IAM execution role

### Role

``` text
FaceDetectionLambdaRole
```

The Lambda execution role needed permission to:

### 1. Write logs

Policy:

``` text
AWSLambdaBasicExecutionRole
```

This lets Lambda write logs to CloudWatch.

### 2. Read objects from S3

Custom policy:

``` text
S3ReadImagesPolicy
```

Permission:

``` text
s3:GetObject
```

Resource:

``` text
arn:aws:s3:::flash-project-bckt/*
```

This became important because Rekognition was being asked to read an
image directly from S3.

### 3. Detect faces using Rekognition

Custom policy:

``` text
RekognitionDetectFacesPolicy
```

Permission:

``` text
rekognition:DetectFaces
```

------------------------------------------------------------------------

## S3 trigger

Lambda was connected to the S3 bucket with:

``` text
Bucket:
flash-project-bckt
```

Event:

``` text
s3:ObjectCreated:*
```

Suffix filter:

``` text
.jpg
```

Meaning:

> Whenever a `.jpg` object is created/uploaded into the bucket, invoke
> the Lambda.

------------------------------------------------------------------------

## API Gateway

### API name

``` text
FaceRekogAPI
```

### Type

``` text
HTTP API
```

### Region

``` text
ap-south-1
```

### Route

``` text
POST /detect-faces
```

### Integration

``` text
FaceRekogFunction
```

### Stage

``` text
$default
```

### Deployment

``` text
Automatic deployment: Enabled
```

### Base invoke URL

``` text
https://o5xzeqqc8d.execute-api.ap-south-1.amazonaws.com
```

### Actual endpoint

``` text
https://o5xzeqqc8d.execute-api.ap-south-1.amazonaws.com/detect-faces
```

------------------------------------------------------------------------

# 4. First version: S3 → Lambda → Rekognition

The project originally started without a webpage.

The goal was simple:

> Upload an image into S3 and automatically detect how many faces are in
> it.

The flow was:

``` text
Upload image
     ↓
S3
     ↓
S3 triggers Lambda
     ↓
Lambda gets bucket + object key
     ↓
Rekognition receives S3Object
     ↓
Rekognition detects faces
     ↓
Lambda counts FaceDetails
     ↓
CloudWatch shows result
```

------------------------------------------------------------------------

# 5. How Lambda gets the S3 image information

An S3-triggered Lambda event contains information about the bucket and
uploaded object.

The Lambda extracts:

``` python
bucket_name = event["Records"][0]["s3"]["bucket"]["name"]
object_key = event["Records"][0]["s3"]["object"]["key"]
```

For example:

``` text
Bucket:
flash-project-bckt

Object:
test1.jpg
```

Then Rekognition is called using:

``` python
response = rekognition.detect_faces(
    Image={
        "S3Object": {
            "Bucket": bucket_name,
            "Name": object_key
        }
    },
    Attributes=["DEFAULT"]
)
```

The important idea is:

> Lambda does not need to download the image itself in this version. It
> gives Rekognition the S3 bucket and object name.

------------------------------------------------------------------------

# 6. The face-counting logic

Rekognition returns something like:

``` python
response["FaceDetails"]
```

This is a list.

For example:

``` python
[
    {...},
    {...},
    {...},
    {...}
]
```

If there are four detected faces:

``` python
len(response["FaceDetails"])
```

returns:

``` text
4
```

Therefore:

``` python
face_count = len(response["FaceDetails"])
```

is the actual face-counting operation.

------------------------------------------------------------------------

# 7. First important bug: Rekognition could not access the S3 object

At one point, a manual Lambda test failed with:

``` text
InvalidS3ObjectException:
Unable to get object metadata from S3.
Check object key, region and/or access permissions.
```

This was not a Rekognition face-detection problem.

The problem was permission/access.

The important things we checked were:

``` text
S3 bucket region = ap-south-1
Lambda region = ap-south-1
```

Then we added:

``` text
s3:GetObject
```

to the Lambda execution role for:

``` text
arn:aws:s3:::flash-project-bckt/*
```

After that, Rekognition could access the S3 image.

------------------------------------------------------------------------

# 8. First successful test

The image:

``` text
DCM09460.JPG
```

was processed successfully.

CloudWatch/Lambda output showed:

``` text
Number of faces detected: 10
```

This proved:

``` text
Lambda → Rekognition
```

was working.

------------------------------------------------------------------------

# 9. Automatic S3 trigger test

Another image was uploaded:

``` text
test1.jpg
```

The S3 trigger automatically invoked Lambda.

CloudWatch showed:

``` text
Bucket: flash-project-bckt
Image: test1.jpg
Number of faces detected: 4
```

This proved the complete event-driven pipeline:

``` text
S3 upload
   ↓
S3 event
   ↓
Lambda
   ↓
Rekognition
   ↓
CloudWatch
```

was working.

At this point the AWS backend itself was functional.

------------------------------------------------------------------------

# 10. Then the project changed: build a web app

The next goal was:

> Instead of manually uploading an image to S3, let a user select an
> image on a webpage and show the number of faces directly on the
> webpage.

The desired experience became:

``` text
Choose File
     ↓
Select image
     ↓
Click "Detect Faces"
     ↓
"4 face(s) detected"
```

We did not want the browser to directly communicate with Rekognition.

Instead:

``` text
Browser
   ↓
API Gateway
   ↓
Lambda
   ↓
Rekognition
```

This is important architecturally.

------------------------------------------------------------------------

# 11. Why API Gateway was needed

Lambda is not naturally a normal browser-facing REST endpoint.

API Gateway provides the HTTP interface.

So this:

``` text
POST /detect-faces
```

becomes the public HTTP endpoint.

API Gateway receives:

``` http
POST /detect-faces
```

and invokes:

``` text
FaceRekogFunction
```

Lambda then performs the AWS work.

So API Gateway is essentially the HTTP front door to Lambda.

------------------------------------------------------------------------

# 12. The web request format

The browser sends JSON like:

``` json
{
    "image": "BASE64_IMAGE_DATA"
}
```

The image itself is converted to Base64 before being placed into JSON.

This means the browser does not upload the raw file directly to API
Gateway.

It does:

``` text
Image file
   ↓
JavaScript
   ↓
Canvas resize/compression
   ↓
JPEG
   ↓
Base64
   ↓
JSON
   ↓
POST
```

------------------------------------------------------------------------

# 13. Why the image was compressed

The test image was:

``` text
7.56 MB
```

Sending the original image directly would have been unnecessarily large.

The JavaScript therefore resizes it so that the maximum dimension is:

``` text
2000 px
```

and converts it to JPEG with:

``` text
quality = 0.8
```

The test image became:

``` text
Original:
7.56 MB

New dimensions:
2000 × 1333

Compressed Base64:
~0.51 MB
```

That was a major improvement.

------------------------------------------------------------------------

# 14. Why Base64 was used

The Lambda HTTP handler expects the image as a string inside JSON.

A binary image cannot simply be placed directly inside normal JSON.

So:

``` text
binary image
     ↓
Base64 encoding
     ↓
string
     ↓
JSON
```

On Lambda:

``` text
JSON
 ↓
Base64 string
 ↓
Base64 decode
 ↓
image bytes
 ↓
Rekognition
```

------------------------------------------------------------------------

# 15. Lambda was modified to support TWO request types

This is one of the most important parts of the project.

The final Lambda does not only understand S3 events.

It checks:

``` python
if "body" in event:
```

If `body` exists:

``` text
HTTP/API Gateway request
```

Otherwise:

``` text
S3 event
```

So the same Lambda can handle both architectures.

------------------------------------------------------------------------

# 16. Final Lambda code

``` python
import json
import base64
import boto3

rekognition = boto3.client("rekognition")


def lambda_handler(event, context):

    # WEB REQUEST
    if "body" in event:

        body = event["body"]

        if event.get("isBase64Encoded", False):
            body = base64.b64decode(body).decode("utf-8")

        data = json.loads(body)

        image_base64 = data["image"]
        image_bytes = base64.b64decode(image_base64)

        response = rekognition.detect_faces(
            Image={
                "Bytes": image_bytes
            },
            Attributes=["DEFAULT"]
        )

        face_count = len(response["FaceDetails"])

        print(f"Number of faces detected: {face_count}")

        return {
            "statusCode": 200,
            "headers": {
                "Content-Type": "application/json",
                "Access-Control-Allow-Origin": "*"
            },
            "body": json.dumps({
                "face_count": face_count
            })
        }

    # S3 EVENT
    else:

        bucket_name = event["Records"][0]["s3"]["bucket"]["name"]
        object_key = event["Records"][0]["s3"]["object"]["key"]

        print(f"Bucket: {bucket_name}")
        print(f"Image: {object_key}")

        response = rekognition.detect_faces(
            Image={
                "S3Object": {
                    "Bucket": bucket_name,
                    "Name": object_key
                }
            },
            Attributes=["DEFAULT"]
        )

        face_count = len(response["FaceDetails"])

        print(f"Number of faces detected: {face_count}")

        return {
            "statusCode": 200,
            "body": json.dumps({
                "face_count": face_count
            })
        }
```

------------------------------------------------------------------------

# 17. Understand the WEB branch deeply

This part:

``` python
if "body" in event:
```

means:

> "Did this Lambda invocation come through an HTTP request?"

API Gateway sends the request body into the Lambda event.

The body contains:

``` json
{
    "image": "BASE64..."
}
```

Then:

``` python
body = event["body"]
```

gets that body.

------------------------------------------------------------------------

# 18. Why `isBase64Encoded` is checked

API Gateway can sometimes encode the entire request body.

So we check:

``` python
if event.get("isBase64Encoded", False):
```

If it is true:

``` python
body = base64.b64decode(body).decode("utf-8")
```

Now we have the actual JSON string.

Then:

``` python
data = json.loads(body)
```

turns JSON into a Python dictionary.

For example:

``` python
data = {
    "image": "...."
}
```

Then:

``` python
image_base64 = data["image"]
```

extracts the Base64 image.

Finally:

``` python
image_bytes = base64.b64decode(image_base64)
```

turns the Base64 string back into actual image bytes.

------------------------------------------------------------------------

# 19. Rekognition HTTP version

Unlike the S3 version, the web request doesn't tell Rekognition:

``` python
S3Object
```

Instead it gives Rekognition the image bytes:

``` python
response = rekognition.detect_faces(
    Image={
        "Bytes": image_bytes
    },
    Attributes=["DEFAULT"]
)
```

So there are two Rekognition input styles in this project:

## S3 route

``` python
Image={
    "S3Object": {
        "Bucket": bucket_name,
        "Name": object_key
    }
}
```

## Web route

``` python
Image={
    "Bytes": image_bytes
}
```

Both eventually call:

``` python
rekognition.detect_faces(...)
```

------------------------------------------------------------------------

# 20. The HTTP response

After detecting faces:

``` python
face_count = len(response["FaceDetails"])
```

Lambda returns:

``` python
{
    "statusCode": 200,
    "headers": {
        "Content-Type": "application/json",
        "Access-Control-Allow-Origin": "*"
    },
    "body": json.dumps({
        "face_count": face_count
    })
}
```

Conceptually, the browser receives:

``` json
{
    "face_count": 4
}
```

The frontend then displays:

``` text
4 face(s) detected
```

------------------------------------------------------------------------

# 21. The frontend

The local webpage was created here:

``` text
D:\downloads\test_project\index.html
```

It contains:

``` text
HTML
+
CSS
+
JavaScript
```

There is no React, Flask, Django, Node.js, or database involved.

It is a plain frontend.

------------------------------------------------------------------------

# 22. Frontend workflow

The JavaScript does roughly this:

``` text
User selects file
        ↓
FileReader/Image object
        ↓
Load image
        ↓
Check dimensions
        ↓
Resize to max 2000 px
        ↓
Draw onto canvas
        ↓
Convert canvas to JPEG
        ↓
Convert JPEG to Base64
        ↓
POST JSON to API Gateway
        ↓
Receive JSON
        ↓
Read face_count
        ↓
Update webpage
```

------------------------------------------------------------------------

# 23. Important frontend code

The API endpoint is:

``` javascript
const response = await fetch(
    "https://o5xzeqqc8d.execute-api.ap-south-1.amazonaws.com/detect-faces",
    {
        method: "POST",
        headers: {
            "Content-Type": "application/json"
        },
        body: JSON.stringify({
            image: base64Image
        })
    }
);
```

This is the exact bridge between the browser and AWS.

------------------------------------------------------------------------

# 24. Why `fetch()` caused a problem initially

The first time the webpage was opened, it was opened directly as:

``` text
file:///D:/downloads/test_project/index.html
```

This seems harmless, but browsers treat local `file://` pages
differently.

The page's origin becomes effectively:

``` text
null
```

Then the browser tries:

``` text
Origin: null
```

when making the cross-origin API request.

The browser first performs a CORS preflight request.

Conceptually:

``` http
OPTIONS /detect-faces

Origin: null
Access-Control-Request-Method: POST
Access-Control-Request-Headers: content-type
```

The browser expected API Gateway to respond with CORS headers.

At first it did not.

Chrome therefore blocked the request.

------------------------------------------------------------------------

# 25. What CORS actually means here

CORS stands for:

``` text
Cross-Origin Resource Sharing
```

The browser has security rules preventing arbitrary webpages from making
certain requests to different origins.

Our frontend:

``` text
http://localhost:5500
```

and our API:

``` text
https://o5xzeqqc8d.execute-api.ap-south-1.amazonaws.com
```

are different origins.

Therefore the browser asks:

> "API Gateway, are you allowing this webpage to call you?"

API Gateway needs to respond with appropriate headers.

------------------------------------------------------------------------

# 26. CORS configuration that finally worked

In API Gateway:

``` text
FaceRekogAPI
    ↓
CORS
```

we configured:

### Allow origin

``` text
*
```

This means:

> Allow requests from any origin.

### Allow headers

``` text
content-type
```

### Allow methods

``` text
POST
OPTIONS
```

### Credentials

``` text
NO
```

### Max age

``` text
0
```

The important resulting response headers were:

``` text
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: OPTIONS,POST
Access-Control-Allow-Headers: content-type
```

------------------------------------------------------------------------

# 27. How we proved CORS was working

We tested the preflight request manually using PowerShell.

With a normal origin:

``` powershell
Invoke-WebRequest `
  -Uri "https://o5xzeqqc8d.execute-api.ap-south-1.amazonaws.com/detect-faces" `
  -Method OPTIONS `
  -Headers @{
      Origin = "http://localhost:5500"
      "Access-Control-Request-Method" = "POST"
      "Access-Control-Request-Headers" = "content-type"
  } `
  -UseBasicParsing
```

The response was:

``` text
StatusCode: 204
```

and, importantly:

``` text
access-control-allow-origin: *
access-control-allow-methods: OPTIONS,POST
access-control-allow-headers: content-type
```

That proved API Gateway's CORS configuration was now active.

------------------------------------------------------------------------

# 28. Why the local Python server fixed the webpage

We then ran:

``` powershell
cd D:\downloads\test_project
python -m http.server 5500
```

This turned the folder into a simple local HTTP server.

Instead of opening:

``` text
file:///D:/downloads/test_project/index.html
```

we opened:

``` text
http://localhost:5500
```

Now the browser sees a normal origin:

``` text
http://localhost:5500
```

rather than:

``` text
null
```

The CORS configuration allows the request.

Therefore:

``` text
Browser
   ↓
OPTIONS
   ↓
API Gateway says:
"Yes, this origin is allowed."
   ↓
POST
   ↓
Lambda
   ↓
Rekognition
   ↓
JSON
```

------------------------------------------------------------------------

# 29. Final successful test

The image used:

``` text
test1.jpg
```

Original size:

``` text
7.56 MB
```

After frontend processing:

``` text
2000 × 1333
```

Compressed Base64 size:

``` text
~0.51 MB
```

The API returned:

``` javascript
{
    face_count: 4
}
```

The webpage displayed:

``` text
4 face(s) detected
```

So the entire browser → AWS → browser loop was successfully verified.

------------------------------------------------------------------------

# 30. What each AWS service is actually doing

This is the part to reread when I forget what the project means.

## S3

Amazon S3 is object storage.

In this project it stores uploaded images for the original S3-based
workflow.

Think:

``` text
S3 = bucket where files live
```

------------------------------------------------------------------------

## Lambda

AWS Lambda runs the backend Python code without me managing a server.

Think:

``` text
Lambda = execute my Python backend
```

It is the actual brain/orchestration code.

------------------------------------------------------------------------

## Rekognition

Amazon Rekognition performs the computer-vision operation.

Think:

``` text
Rekognition = "look at this image and tell me about the faces"
```

I specifically used:

``` text
DetectFaces
```

------------------------------------------------------------------------

## API Gateway

API Gateway exposes Lambda through HTTP.

Think:

``` text
API Gateway = HTTP front door to Lambda
```

It turns:

``` text
POST /detect-faces
```

into a Lambda invocation.

------------------------------------------------------------------------

## IAM

IAM controls permissions.

Think:

``` text
IAM = who is allowed to do what
```

The Lambda role was given permission to:

``` text
write CloudWatch logs
read S3 objects
call Rekognition DetectFaces
```

------------------------------------------------------------------------

## CloudWatch

CloudWatch collects Lambda logs.

Think:

``` text
CloudWatch = where I look to see what Lambda actually did
```

For example:

``` text
Bucket: flash-project-bckt
Image: test1.jpg
Number of faces detected: 4
```

------------------------------------------------------------------------

# 31. Why the same Lambda can have two branches

The Lambda is essentially doing:

``` python
if "body" in event:
    # HTTP request
else:
    # S3 event
```

This works because AWS sends different event structures.

### S3 event

Looks conceptually like:

``` json
{
    "Records": [
        {
            "s3": {
                "bucket": {
                    "name": "flash-project-bckt"
                },
                "object": {
                    "key": "test1.jpg"
                }
            }
        }
    ]
}
```

### API Gateway event

Contains something conceptually like:

``` json
{
    "body": "{\"image\":\"BASE64_DATA\"}"
}
```

So the Lambda determines which world it is operating in based on the
event structure.

------------------------------------------------------------------------

# 32. One subtle architectural point

The S3 workflow and browser workflow are now somewhat independent.

## S3 workflow

``` text
S3 → Lambda → Rekognition
```

The image does not need to travel through API Gateway.

## Browser workflow

``` text
Browser → API Gateway → Lambda → Rekognition
```

The browser image does not need to be uploaded to S3.

Both ultimately use:

``` text
FaceRekogFunction
```

and:

``` text
Amazon Rekognition
```

------------------------------------------------------------------------

# 33. Why we did NOT put Rekognition credentials in JavaScript

This is important.

The browser should **not** contain:

``` text
AWS Access Key
AWS Secret Key
```

or any other AWS secret.

That would expose credentials to anyone using the webpage.

Instead:

``` text
Browser
   ↓
API Gateway
   ↓
Lambda
   ↓
AWS SDK / IAM role
   ↓
Rekognition
```

Lambda uses its IAM execution role.

Therefore AWS credentials stay on the AWS side.

------------------------------------------------------------------------

# 34. The role of boto3

The Lambda uses:

``` python
import boto3
```

and creates:

``` python
rekognition = boto3.client("rekognition")
```

`boto3` is the AWS SDK for Python.

It lets Python communicate with AWS services.

For example:

``` python
rekognition.detect_faces(...)
```

is a Python call to the Rekognition API.

------------------------------------------------------------------------

# 35. Why `Attributes=["DEFAULT"]` is there

The Rekognition call uses:

``` python
Attributes=["DEFAULT"]
```

This asks Rekognition for the default face information.

For this project, we don't need all the information individually.

We only care about:

``` python
len(response["FaceDetails"])
```

because that gives the number of detected faces.

------------------------------------------------------------------------

# 36. What the frontend actually knows

The frontend does NOT perform face detection.

It does not contain an ML model.

It does not use OpenCV.

It does not use TensorFlow.

It does not use Rekognition directly.

Its job is only:

``` text
select image
→ prepare image
→ send image
→ receive result
→ display result
```

The actual computer vision happens in:

``` text
Amazon Rekognition
```

------------------------------------------------------------------------

# 37. Why the browser compresses the image but Lambda doesn't

The browser is doing preprocessing to reduce request size:

``` text
7.56 MB
    ↓
resize
    ↓
JPEG compression
    ↓
~0.51 MB Base64
```

Lambda receives the already-compressed image.

This makes the web request much smaller.

It is a practical example of putting lightweight preprocessing on the
client before sending data to a backend.

------------------------------------------------------------------------

# 38. Complete request lifecycle

Let's trace one request from beginning to end.

Suppose I select:

``` text
test1.jpg
```

which contains four people.

## Step 1 --- File selection

Browser gets:

``` text
test1.jpg
```

------------------------------------------------------------------------

## Step 2 --- Image loading

JavaScript loads the image.

------------------------------------------------------------------------

## Step 3 --- Resize

The image is resized so its maximum dimension is 2000 px.

Result:

``` text
2000 × 1333
```

------------------------------------------------------------------------

## Step 4 --- Compression

Canvas converts it to JPEG:

``` javascript
canvas.toDataURL("image/jpeg", 0.8)
```

------------------------------------------------------------------------

## Step 5 --- Base64

The Data URL contains something like:

``` text
data:image/jpeg;base64,/9j/4AAQ...
```

The code removes the prefix:

``` javascript
const base64Image = compressedImage.split(",")[1];
```

------------------------------------------------------------------------

## Step 6 --- JSON

The browser creates:

``` json
{
    "image": "BASE64..."
}
```

------------------------------------------------------------------------

## Step 7 --- POST

The browser calls:

``` text
POST /detect-faces
```

------------------------------------------------------------------------

## Step 8 --- API Gateway

API Gateway receives the HTTP request and invokes:

``` text
FaceRekogFunction
```

------------------------------------------------------------------------

## Step 9 --- Lambda parses request

Lambda extracts:

``` python
data["image"]
```

------------------------------------------------------------------------

## Step 10 --- Decode

Base64 becomes bytes:

``` python
image_bytes = base64.b64decode(image_base64)
```

------------------------------------------------------------------------

## Step 11 --- Rekognition

Lambda sends:

``` python
Image={
    "Bytes": image_bytes
}
```

to:

``` text
DetectFaces
```

------------------------------------------------------------------------

## Step 12 --- Rekognition response

Rekognition returns:

``` python
FaceDetails
```

with four entries.

------------------------------------------------------------------------

## Step 13 --- Count

Lambda executes:

``` python
face_count = len(response["FaceDetails"])
```

Result:

``` text
4
```

------------------------------------------------------------------------

## Step 14 --- JSON response

Lambda returns:

``` json
{
    "face_count": 4
}
```

------------------------------------------------------------------------

## Step 15 --- Browser

JavaScript reads:

``` javascript
data.face_count
```

and displays:

``` text
4 face(s) detected
```

------------------------------------------------------------------------

# 39. Why OPTIONS appeared even though I only created POST

This is another important concept.

The browser may send:

``` text
OPTIONS
```

before:

``` text
POST
```

because it wants to perform a **CORS preflight**.

It is basically asking:

``` text
"Can I send this POST request with this Content-Type from this origin?"
```

The actual request is still:

``` text
POST /detect-faces
```

OPTIONS is just the browser's permission check.

That is why CORS configuration included:

``` text
OPTIONS
POST
```

------------------------------------------------------------------------

# 40. Why the API returned 204 for OPTIONS

The successful preflight response was:

``` text
204 No Content
```

That's normal.

The important thing wasn't the body.

The important thing was the headers:

``` text
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: OPTIONS,POST
Access-Control-Allow-Headers: content-type
```

Those headers tell the browser:

> This request is allowed.

------------------------------------------------------------------------

# 41. Why `file://` was the problem

This is worth remembering:

``` text
file:///D:/downloads/test_project/index.html
```

is not the same as:

``` text
http://localhost:5500
```

The first is a local file.

The second is a webpage being served over HTTP.

For frontend development involving APIs, use a local development server.

In this project:

``` powershell
python -m http.server 5500
```

was enough.

------------------------------------------------------------------------

# 42. How to restart the project later

If I come back to this project after months and forget everything:

## Step 1 --- Start the frontend server

Open PowerShell:

``` powershell
cd D:\downloads\test_project
python -m http.server 5500
```

Keep that terminal open.

------------------------------------------------------------------------

## Step 2 --- Open browser

Go to:

``` text
http://localhost:5500
```

------------------------------------------------------------------------

## Step 3 --- Select an image

Choose a `.jpg` image.

------------------------------------------------------------------------

## Step 4 --- Click

``` text
Detect Faces
```

------------------------------------------------------------------------

## Step 5 --- Expected result

Something like:

``` text
4 face(s) detected
```

------------------------------------------------------------------------

# 43. If the webpage says "Failed to connect to the API"

Do NOT immediately rewrite the code.

Check these things in order.

## Check 1 --- Is the Python server running?

``` powershell
python -m http.server 5500
```

------------------------------------------------------------------------

## Check 2 --- Did I open:

``` text
http://localhost:5500
```

and NOT:

``` text
file:///...
```

------------------------------------------------------------------------

## Check 3 --- Check browser console

Press:

``` text
F12
```

and look at:

``` text
Console
```

------------------------------------------------------------------------

## Check 4 --- Check CORS

API Gateway:

``` text
FaceRekogAPI
→ CORS
```

Expected:

``` text
Allow origin:
*

Allow methods:
OPTIONS
POST

Allow headers:
content-type
```

------------------------------------------------------------------------

## Check 5 --- Test OPTIONS

``` powershell
Invoke-WebRequest `
  -Uri "https://o5xzeqqc8d.execute-api.ap-south-1.amazonaws.com/detect-faces" `
  -Method OPTIONS `
  -Headers @{
      Origin = "http://localhost:5500"
      "Access-Control-Request-Method" = "POST"
      "Access-Control-Request-Headers" = "content-type"
  } `
  -UseBasicParsing
```

Expected:

``` text
StatusCode: 204
```

and:

``` text
access-control-allow-origin: *
access-control-allow-methods: OPTIONS,POST
access-control-allow-headers: content-type
```

------------------------------------------------------------------------

# 44. If Lambda fails

Go to:

``` text
AWS Lambda
→ FaceRekogFunction
→ Monitor
→ View CloudWatch logs
```

Look for:

``` text
Number of faces detected: X
```

or an exception.

------------------------------------------------------------------------

# 45. If Rekognition gives an S3 error

Remember the S3 route needs:

``` text
s3:GetObject
```

and the object must be accessible to the Lambda/Rekognition workflow.

Check:

``` text
Bucket:
flash-project-bckt

Region:
ap-south-1
```

------------------------------------------------------------------------

# 46. If the S3 trigger doesn't fire

Check:

``` text
S3
→ flash-project-bckt
→ Properties
→ Event notifications
```

Expected:

``` text
Event:
s3:ObjectCreated:*

Suffix:
.jpg

Destination:
FaceRekogFunction
```

------------------------------------------------------------------------

# 47. If the API itself changes

The current API endpoint is:

``` text
https://o5xzeqqc8d.execute-api.ap-south-1.amazonaws.com/detect-faces
```

If the API is deleted/recreated, this URL may change.

If the frontend suddenly stops working after recreating API Gateway,
check:

``` javascript
fetch("CURRENT_API_ENDPOINT")
```

inside:

``` text
index.html
```

------------------------------------------------------------------------

# 48. Current project inventory

  ------------------------------------------------------------------------------------------------------------
  Component                           Name / Value
  ----------------------------------- ------------------------------------------------------------------------
  S3 bucket                           `flash-project-bckt`

  AWS region                          `ap-south-1`

  Lambda                              `FaceRekogFunction`

  IAM role                            `FaceDetectionLambdaRole`

  Lambda basic logging                `AWSLambdaBasicExecutionRole`

  Rekognition policy                  `RekognitionDetectFacesPolicy`

  S3 read policy                      `S3ReadImagesPolicy`

  S3 event                            `s3:ObjectCreated:*`

  S3 filter                           `.jpg`

  API Gateway                         `FaceRekogAPI`

  API type                            HTTP API

  Route                               `POST /detect-faces`

  Stage                               `$default`

  Deployment                          Automatic

  API endpoint                        `https://o5xzeqqc8d.execute-api.ap-south-1.amazonaws.com/detect-faces`

  CORS origin                         `*`

  CORS methods                        `OPTIONS`, `POST`

  CORS headers                        `content-type`

  Frontend                            `D:\downloads\test_project\index.html`

  Local server                        Python HTTP server

  Local port                          `5500`

  Local URL                           `http://localhost:5500`
  ------------------------------------------------------------------------------------------------------------

------------------------------------------------------------------------

# 49. What I learned from this project

This project was not just "face detection."

I touched several important backend/cloud concepts.

## AWS IAM

I learned that:

> Code running in AWS still needs explicit permissions to access other
> AWS services.

Lambda could exist but still fail to access S3 or Rekognition until the
IAM role allowed it.

------------------------------------------------------------------------

## Event-driven architecture

S3 can trigger Lambda automatically.

That means:

``` text
something happens
     ↓
event
     ↓
Lambda runs
```

No server needs to constantly check whether a file has arrived.

------------------------------------------------------------------------

## Serverless computing

Lambda means I don't have to maintain:

``` text
EC2 server
OS
patching
server process
scaling configuration
```

AWS runs the function when invoked.

------------------------------------------------------------------------

## API architecture

I learned that:

``` text
frontend
   ↓
API
   ↓
backend
   ↓
service
```

is a common architecture.

In this project:

``` text
HTML/JS
   ↓
API Gateway
   ↓
Lambda
   ↓
Rekognition
```

------------------------------------------------------------------------

## HTTP methods

I used:

``` text
POST
```

for the actual detection request.

And encountered:

``` text
OPTIONS
```

because of CORS preflight.

------------------------------------------------------------------------

## JSON

The frontend and backend communicate using JSON:

``` json
{
    "image": "..."
}
```

and:

``` json
{
    "face_count": 4
}
```

------------------------------------------------------------------------

## Base64

I learned how binary data can be represented as text:

``` text
image bytes
    ↓
Base64
    ↓
JSON
```

and then reversed:

``` text
Base64
    ↓
bytes
    ↓
image
```

------------------------------------------------------------------------

## CORS

I learned that a browser can block a request even when:

``` text
the API is online
the URL is correct
Lambda is working
```

because the browser's cross-origin security rules may reject it.

------------------------------------------------------------------------

## Local development servers

I learned why:

``` text
file://
```

and:

``` text
http://localhost:5500
```

are meaningfully different for browser security.

------------------------------------------------------------------------

## CloudWatch

I learned that logs are essential for figuring out what happened inside
a serverless function.

------------------------------------------------------------------------

# 50. The most important mental model

If I forget everything else, remember this:

``` text
S3
=
storage

Lambda
=
my Python backend

Rekognition
=
AI/computer vision service

API Gateway
=
HTTP entry point

IAM
=
permissions

CloudWatch
=
logs

Browser
=
frontend
```

And the main web architecture is:

``` text
                 INTERNET
                     │
                     ▼
             ┌───────────────┐
             │    Browser    │
             │ HTML/CSS/JS   │
             └───────┬───────┘
                     │
                     │ POST image
                     ▼
             ┌───────────────┐
             │ API Gateway   │
             │ /detect-faces│
             └───────┬───────┘
                     │
                     ▼
             ┌───────────────┐
             │    Lambda     │
             │ Python/boto3  │
             └───────┬───────┘
                     │
                     ▼
             ┌───────────────┐
             │ Rekognition   │
             │ DetectFaces   │
             └───────┬───────┘
                     │
                     │ FaceDetails
                     ▼
             ┌───────────────┐
             │    Lambda     │
             │ len(FaceDetails)
             └───────┬───────┘
                     │
                     │ JSON
                     ▼
             ┌───────────────┐
             │    Browser    │
             │ 4 faces       │
             └───────────────┘
```

------------------------------------------------------------------------

# 51. What makes this a "serverless application"?

There is a temptation to think:

> "I only wrote a Lambda function, so I built a Lambda project."

Not anymore.

The final system has multiple managed services working together:

``` text
S3
+
Lambda
+
IAM
+
Rekognition
+
API Gateway
+
CloudWatch
+
Browser frontend
```

There is no traditional always-running backend server.

That is why this is a small **serverless application**.

------------------------------------------------------------------------

# 52. Things I should NOT forget

## Don't open the webpage using:

``` text
file:///...
```

Use:

``` text
http://localhost:5500
```

with:

``` powershell
python -m http.server 5500
```

------------------------------------------------------------------------

## Don't put AWS secret keys in the frontend

The browser should never contain private AWS credentials.

------------------------------------------------------------------------

## Don't confuse CORS with Lambda

CORS is primarily a browser/API access-control issue.

If Lambda works from the AWS console but the browser fails, CORS is one
of the first things to inspect.

------------------------------------------------------------------------

## Don't confuse API Gateway with Rekognition

API Gateway does not detect faces.

It only handles the HTTP/API layer.

Rekognition performs face detection.

------------------------------------------------------------------------

## Don't confuse Lambda with Rekognition

Lambda contains my Python logic.

Rekognition is the AWS AI service doing the actual detection.

------------------------------------------------------------------------

# 53. Project status

## Backend

``` text
✅ S3 bucket
✅ S3 trigger
✅ Lambda
✅ IAM role
✅ S3 read permission
✅ Rekognition permission
✅ Rekognition face detection
✅ CloudWatch logging
```

## API

``` text
✅ HTTP API
✅ POST /detect-faces
✅ Lambda integration
✅ $default stage
✅ Automatic deployment
✅ CORS
```

## Frontend

``` text
✅ HTML
✅ CSS
✅ Image selection
✅ Image preview
✅ Resize
✅ JPEG compression
✅ Base64 encoding
✅ fetch() request
✅ JSON response handling
✅ Face count display
```

## End-to-end

``` text
✅ Browser → API Gateway
✅ API Gateway → Lambda
✅ Lambda → Rekognition
✅ Rekognition → Lambda
✅ Lambda → API Gateway
✅ API Gateway → Browser
```

Final verified result:

``` text
4 face(s) detected
```

------------------------------------------------------------------------

# 54. One-line summary of the entire project

> **I built a serverless face-detection web application where a browser
> compresses an image and sends it as Base64 JSON to an API Gateway HTTP
> endpoint, API Gateway invokes a Python Lambda function, Lambda sends
> the image bytes to Amazon Rekognition's DetectFaces API using IAM
> permissions, counts the returned FaceDetails, and sends the face count
> back to the browser; the same Lambda also supports automatic
> S3-triggered image processing and CloudWatch logging.**

------------------------------------------------------------------------

# 55. If I come back six months later

Read these five lines first:

``` text
S3 = storage
API Gateway = HTTP entry point
Lambda = Python backend
Rekognition = face detection
CloudWatch = logs
```

Then remember:

``` text
WEB:

Browser
  ↓
POST /detect-faces
  ↓
API Gateway
  ↓
FaceRekogFunction
  ↓
Rekognition
  ↓
face_count
  ↓
Browser


S3:

S3 upload
  ↓
ObjectCreated event
  ↓
FaceRekogFunction
  ↓
Rekognition
  ↓
CloudWatch
```

And if the local webpage doesn't work:

``` powershell
cd D:\downloads\test_project
python -m http.server 5500
```

Then open:

``` text
http://localhost:5500
```

That's the whole fucking project.
