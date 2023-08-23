<p data-pm-slice="0 0 []"></p>

  | GET | PUT
-- | -- | --
By | IAM User | IAM User
Files | All | All

<pre><code>{
    "Version": "2012-10-17",
    "Id": "Policy1648012286610",
    "Statement": [
        {
            "Sid": "GET-s3-objects",
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::cloudfront:user/CloudFront Origin Access Identity &lt;ID&gt;"
            },
            "Action": [
                "s3:GetObject",
                "s3:GetObjectAcl"
            ],
            "Resource": [
                "arn:aws:s3:::&lt;BUCKET-NAME&gt;/*.PNG",
                "arn:aws:s3:::&lt;BUCKET-NAME&gt;/*.png",
                "arn:aws:s3:::&lt;BUCKET-NAME&gt;/*.ZIP",
                "arn:aws:s3:::&lt;BUCKET-NAME&gt;/*.zip",
                "arn:aws:s3:::&lt;BUCKET-NAME&gt;/*.msi",
                "arn:aws:s3:::&lt;BUCKET-NAME&gt;/*.MSI",
                "arn:aws:s3:::&lt;BUCKET-NAME&gt;/*.tz",
                "arn:aws:s3:::&lt;BUCKET-NAME&gt;/*.TZ",
                "arn:aws:s3:::&lt;BUCKET-NAME&gt;/*.dmg",
                "arn:aws:s3:::&lt;BUCKET-NAME&gt;/*.DMG"
            ]
        },
        {
            "Sid": "PUT-s3-objects",
            "Effect": "Allow",
            "Principal": {
                "AWS": "&lt;IAM_USER_ARN&gt;"
            },
            "Action": [
                "s3:PutObject",
                "s3:PutObjectAcl"
            ],
            "Resource": [
                "arn:aws:s3:::&lt;BUCKET-NAME&gt;/*.PNG",
                "arn:aws:s3:::&lt;BUCKET-NAME&gt;/*.png",
                "arn:aws:s3:::&lt;BUCKET-NAME&gt;/*.ZIP",
                "arn:aws:s3:::&lt;BUCKET-NAME&gt;/*.zip",
                "arn:aws:s3:::&lt;BUCKET-NAME&gt;/*.msi",
                "arn:aws:s3:::&lt;BUCKET-NAME&gt;/*.MSI",
                "arn:aws:s3:::&lt;BUCKET-NAME&gt;/*.tz",
                "arn:aws:s3:::&lt;BUCKET-NAME&gt;/*.TZ",
                "arn:aws:s3:::&lt;BUCKET-NAME&gt;/*.dmg",
                "arn:aws:s3:::&lt;BUCKET-NAME&gt;/*.DMG"
            ]
        },
        {
            "Sid": "PUT-s3-objects",
            "Effect": "Deny",
            "Principal": {
                "AWS": "&lt;IAM_USER_ARN&gt;"
            },
            "Action": [
                "s3:PutObject",
                "s3:PutObjectAcl"
            ],
            "NotResource": [
                "arn:aws:s3:::&lt;BUCKET-NAME&gt;/*.PNG",
                "arn:aws:s3:::&lt;BUCKET-NAME&gt;/*.png",
                "arn:aws:s3:::&lt;BUCKET-NAME&gt;/*.ZIP",
                "arn:aws:s3:::&lt;BUCKET-NAME&gt;/*.zip",
                "arn:aws:s3:::&lt;BUCKET-NAME&gt;/*.msi",
                "arn:aws:s3:::&lt;BUCKET-NAME&gt;/*.MSI",
                "arn:aws:s3:::&lt;BUCKET-NAME&gt;/*.tz",
                "arn:aws:s3:::&lt;BUCKET-NAME&gt;/*.TZ",
                "arn:aws:s3:::&lt;BUCKET-NAME&gt;/*.dmg",
                "arn:aws:s3:::&lt;BUCKET-NAME&gt;/*.DMG"
            ]
        }
    ]
}</code></pre><p></p>