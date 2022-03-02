# Basics
Welcome to the DS Repo for Story Squad. It can be a little overwhelming for new cohorts, so here are the basics that you need. The following recommendations in this `Basics` section for future cohorts were made on 12/17/21.
 
- First, [here](https://bloomtech.notion.site/DS-Video-Archive-bef99d6bc5224e02944bb5aae4394148) is a link to our DS Video Archive. It has powerpoints and videos walking through everything from cloning this repo to your computer to building your own custom OCR model from scratch(which you don’t *have* to do, thanks to Docker!).
 
- We have a Dockerfile set up, and instructions to use it can be found in the [`custom_tesseract_training`](https://github.com/BloomTech-Labs/scribble-stadium-ds/tree/main/custom_tesseract_training) folder. This README walks you through connecting to Docker, how and where our data is stored, and how to tune and save a new model. *Improving our OCR model is one of our main tasks on the Data Science side of the project, so future cohorts should focus attention on this.*
 
- In the [`app`](https://github.com/BloomTech-Labs/scribble-stadium-ds/tree/main/app) folder, you will find all of the files and endpoints related to the API and how they interact with each other. The folder README gives a visual of the story submission workflow.
 
- The current data we have is stored in the [`data`](https://github.com/BloomTech-Labs/scribble-stadium-ds/tree/main/data) folder. In the future we want to move these samples to S3 Cloud storage buckets, so that they aren’t saved on Github. We’ve also been looking into data augmentation techniques to generate more data to train with.
 
- The README of the [`data management`](https://github.com/BloomTech-Labs/scribble-stadium-ds/tree/main/data_management) folder walks through the data cleaning pipeline, to prepare a story submission to be used by our model. Currently, this is done manually. *An important task for future cohorts will be to automate this process.*
 
- The [`notebooks`](https://github.com/BloomTech-Labs/scribble-stadium-ds/tree/main/notebooks) folder has a range of topics from clustering methods, creation of the crop cloud, endpoint relationships, and more. These can give you background on how the crop cloud and other features were created. If you are working on a notebook that will be valuable for others, you can add it here.

- As new cohorts make updates and create new features to the repo, *be sure to add your progress and updates here for a better onboarding experience.*



# **Infrastructure**
The infrastructure of the DS API is handled by AWS Elastic Beanstalk Service using Docker containers.

These links were important to learn where to start with `AWS`:
- [The Official labs guide for DS](https://docs.labs.lambdaschool.com/data-science/)
- [A guide to setting up HTTPS on Route 53 (may require APL)](https://docs.labs.lambdaschool.com/guides/aws/elastic-beanstalk/elastic-beanstalk-dns)
- [AWS EBS Dashboard](https://console.aws.amazon.com/elasticbeanstalk/home?region=us-east-1#/environments)


## **API Endpoints**
<img src="https://raw.githubusercontent.com/BloomTech-Labs/scribble-stadium-ds/36808166ef02a65cf4d40e60ad510f5e574e735e/assets/endpoints.png" alt="arch diagram"/>


## Running the API
Use the following to run the API in the background of your machine:
`docker-compose -f docker-compose.yml up --build -d api`

*Note!:* The API will fail to initiate unless you have a valid `GOOGLE_CREDS` environment variable set. This environment variable points to the contents of a credential file (application or service) generated from the google cloud console. If you have a credential file downloaded, simply run the following to place the file contents into the environment variable:

`export GOOGLE_CREDS=$(cat <PATH TO CREDENTIAL FILE>)` 

☝️ you can place the above code in your `.bashrc` or `.zshrc` file to have your shell automatically execute this everytime you open it. 

The logs will be available via the Docker UI or by using `docker-compose logs train` to see logged outupts.

- Submission subroute:
   - This subroute deals with original copy uploads of the user generated content (UGC).

   - URLs in these endpoints are verified via a SHA512 checksum that accompanies the file. These hashes are used to add an extra layer of protection to make sure that the file that is passed to the web backend and uploaded to the S3 bucket is indeed the file that we are grading.

   - In the `/text` endpoint, the transcription service and `squad_score` method are used to transcribe, flag, and score submissions,

   - A particular note about the `/cluster` endpoint. Because of the limitations with Pydantic data modeling package, we could not structure a proper request body model.
   Our request body was structured with cohort IDs as the dictionary keys, then nested dictionaries inside each contained submissionIDs as keys. Given that the cluster endpoint was a late implementation into the project, we were bound by these limitations and therefore built a model around the existing request body. in future iterations **we would HIGHLY RECOMMEND changing the request body of this endpoint** so that a proper Pydantic model can be used to build out the SwaggerUI example request body.


### **Security**
<img src="https://github.com/BloomTech-Labs/scribble-stadium-ds/raw/36808166ef02a65cf4d40e60ad510f5e574e735e/assets/security_diagram.png" alt="security"/>

- Functionality
   - Currently there is an APIRoute class that can plug into the application router for different endpoints. This function takes all incoming requests and separates the authorization header from the request client to check if that client is authorized to use the API endpoints.

- Process
   - Initially this functionality was going to get handled by the [FastAPI.middleware decorator](https://fastapi.tiangolo.com/tutorial/middleware/) to declare a custom function as middleware which is supposed to have the exact same functionality as the class that we implemented. However, during testing it was clear that the middleware function was ineffective. The function has a limited scope that it can work with, which for FastAPI that is restricted to HTTP requests made from a web browser. When hitting the endpoints from an unauthorized client through Python, the middleware function would not trigger and check the request client header. To get around this limited functionality of the built-in middleware, we customized the service that the middleware uses to receive its hook. The documentation for doing so can be found on the [FastAPI Documentation here](https://fastapi.tiangolo.com/advanced/custom-request-and-route/)
- Future Considerations
   - This method is clearly a bit of a workaround. In future iterations, this class could be completely reworked into a framework for adding custom middleware solutions that are not restricted to HTTP network traffic.
   - In our application, the value of `DS_SECRET_TOKEN` is static. In future iterations this should be given routes to regenerate new tokens and deprecate compromised or old tokens. Adding this functionality would increase the security of the tokens and decrease the attack vectors that could be exploited in a production server.

### **Wordcloud Feature**

- API
   - app/api/wordcloud_database.py is an endpoint that works with the front end to create a word cloud from the most complex words in a story submission. app/utils/wordcloud contains the algorithms used to determine complex words. This API fetches demo data from an RDS database that holds 167 stories. The endpoint requires the user to choose the story ID (1-167), and then returns all the words in the story, along with the weight of the words according to how complex it is (all the weights of the document added together equals 1). Front end takes the words and weights and creates an animated word cloud with it.

### **Crop Cloud Setup**

- Crop Cloud animation deployment
  - Whitelist your IP on the relevant RDS database -> (crop-cloud-database)
  - Fast API should be up and deployable, ready to provide gif with default values
  - Input correct username, data-base name, and other credentials for access in .env 

- Static picture Deployment (located in crop_cloud_original.py)
  - Obtain story_images.zip file from instructors
  - Place zip file in the '/data/' folder
  - Install Tesseract Binary
  - make sure your program can find where tesseract has been installed, and you should be good to go.



