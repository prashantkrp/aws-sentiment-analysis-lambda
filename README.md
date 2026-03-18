# AWS Sentiment Analysis using Lambda, Boto3 and Amazon Comprehend

---

## 📌 Assignment Title
Analyze Sentiment of User Reviews Using AWS Lambda and Amazon Comprehend

---

## 🎯 Objective
To automatically analyze and categorize the sentiment of user reviews using Amazon Comprehend through an AWS Lambda function.

---

## 🛠️ Services Used
- AWS Lambda  
- Amazon Comprehend  
- IAM (Identity and Access Management)  
- CloudWatch  

---

## ⚙️ Steps Performed

### 1. IAM Role Creation
- Created a new IAM role for Lambda
- Attached policies:
  - ComprehendFullAccess  
  - AWSLambdaBasicExecutionRole  

📸 Screenshot:  
![IAM Role](screenshots/IAM-Role.png)

---

### 2. Lambda Function Creation
- Created Lambda function named **SentimentAnalyzer**
- Runtime: Python 3.x
- Assigned IAM role

📸 Screenshot:  
![Lambda Created](screenshots/Lambda-function-created.png)

---

### 3. Lambda Function Code
- Implemented Boto3 script to:
  - Extract review from event
  - Analyze sentiment using Amazon Comprehend
  - Log results

📸 Screenshot:  
![Lambda Code](screenshots/lambdat-function-code-deployement.png)

---

### 4. Test Event Configuration
- Created test event with sample JSON input:
{
"review": "This product is amazing! I really loved it."
}


📸 Screenshot:  
![Test Event](screenshots/Test-event-successfull.png)

---

### 5. Execution Result
- Lambda executed successfully
- Sentiment detected: **POSITIVE**

📸 Screenshot:  
![Execution Result](screenshots/Test-successfull.png)

---

### 6. GitHub Upload
- Project pushed using AWS CloudShell and Git

📸 Screenshot:  
![GitHub Push](screenshots/pushing-to-github.png)

---

## 📊 Output
- Input Review → "This product is amazing! I really loved it."
- Output Sentiment → **POSITIVE**

---

## 🚀 Conclusion
Successfully implemented sentiment analysis using AWS Lambda and Amazon Comprehend. The system can automatically process user reviews and classify them into sentiments like Positive, Negative, Neutral, or Mixed.

---

## 👨‍💻 Author
Prashant Kumar
