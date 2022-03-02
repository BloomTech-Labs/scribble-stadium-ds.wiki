# OCR


## Creating an OCR Experiment
TODO

## Providing Training Data  (Ground Truth)

Tesseract requires training data that appears in very particular format. All the training data must be placed in a folder nested within `data/`. This folder must be named `<MODEL_NAME>-ground-truth` where `<MODEL_NAME>` is any name of your choice. Each training image in the folder must be in `.tiff` or `.png` format. Each image must have an accompanying file with the same file name but the extension `.gt.txt` and not the image extension. This textfile contains the "ground truth" or the text you'd like Tesseract to learn to extract. 

- Place ground truth consisting of line images and transcriptions in the folder `data/MODEL_NAME-ground-truth`. This list of files will be split into training and evaluation data, the ratio is defined by the `RATIO_TRAIN` variable.
- Images must be TIFF and have the extension `.tif` or PNG and have the extension `.png`, `.bin.png` or `.nrm.png`.
- Transcriptions must be single-line plain text and have the same name as the line image but with the image extension replaced by `.gt.txt`.
- The repository contains a ZIP archive with sample ground truth, see [ocrd-testset.zip](https://github.com/tesseract-ocr/tesstrain/blob/main/ocrd-testset.zip). Extract it to `./data/foo-ground-truth` and run make training.

NOTE: If you want to generate line images for transcription from a full page, see tips in [issue 7](https://github.com/tesseract-ocr/tesstrain/issues/7) and in particular [@shreeshrii's shell script](https://github.com/tesseract-ocr/tesstrain/issues/7#issuecomment-419714852).

#### Important Notes about `.gt.txt` files

- `.gt.txt` files should only contain characters as they appear in the corresponding image (one line/row only).
- `.gt.txt` files should match the image file character for character, including backwards letters and misspelled words where possible.


#### Limitations of Tesseract

- Sideways/perpendicular text cannot be processed by the OCR - Automatic rejection
![90](https://user-images.githubusercontent.com/79892558/155460927-8d856ddf-0d3c-44e5-8b0d-101afde69146.jpg)

- Watermarks will interfere with the OCR - Automatic rejection
![Image from iOS (15)](https://user-images.githubusercontent.com/79892558/155460756-5939ffa9-54e2-4fb7-87fa-9e1a7f81c9a0.jpg)




# API

## Running the API
Use the following to run the API in the background of your machine:
`docker-compose -f docker-compose.yml up --build -d api`

*Note!:* The API will fail to initiate unless you have a valid `GOOGLE_CREDS` environment variable set. This environment variable points to the contents of a credential file (application or service) generated from the google cloud console. If you have a credential file downloaded, simply run the following to place the file contents into the environment variable:

`export GOOGLE_CREDS=$(cat <PATH TO CREDENTIAL FILE>)` 

☝️ you can place the above code in your `.bashrc` or `.zshrc` file to have your shell automatically execute this everytime you open it. 

The logs will be available via the Docker UI or by using `docker-compose logs train` to see logged outupts.



## **API Endpoints**
<img src="https://raw.githubusercontent.com/BloomTech-Labs/scribble-stadium-ds/36808166ef02a65cf4d40e60ad510f5e574e735e/assets/endpoints.png" alt="arch diagram"/>

### **Upload Submission**
   - This subroute deals with original copy uploads of the user generated content (UGC).

   - URLs in these endpoints are verified via a SHA512 checksum that accompanies the file. These hashes are used to add an extra layer of protection to make sure that the file that is passed to the web backend and uploaded to the S3 bucket is indeed the file that we are grading.

   - In the `/text` endpoint, the transcription service and `squad_score` method are used to transcribe, flag, and score submissions,

   - A particular note about the `/cluster` endpoint. Because of the limitations with Pydantic data modeling package, we could not structure a proper request body model.
   Our request body was structured with cohort IDs as the dictionary keys, then nested dictionaries inside each contained submissionIDs as keys. Given that the cluster endpoint was a late implementation into the project, we were bound by these limitations and therefore built a model around the existing request body. in future iterations **we would HIGHLY RECOMMEND changing the request body of this endpoint** so that a proper Pydantic model can be used to build out the SwaggerUI example request body.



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


## **Securing the API**
<img src="https://github.com/BloomTech-Labs/scribble-stadium-ds/raw/36808166ef02a65cf4d40e60ad510f5e574e735e/assets/security_diagram.png" alt="security"/>

- Functionality
   - Currently there is an APIRoute class that can plug into the application router for different endpoints. This function takes all incoming requests and separates the authorization header from the request client to check if that client is authorized to use the API endpoints.

- Process
   - Initially this functionality was going to get handled by the [FastAPI.middleware decorator](https://fastapi.tiangolo.com/tutorial/middleware/) to declare a custom function as middleware which is supposed to have the exact same functionality as the class that we implemented. However, during testing it was clear that the middleware function was ineffective. The function has a limited scope that it can work with, which for FastAPI that is restricted to HTTP requests made from a web browser. When hitting the endpoints from an unauthorized client through Python, the middleware function would not trigger and check the request client header. To get around this limited functionality of the built-in middleware, we customized the service that the middleware uses to receive its hook. The documentation for doing so can be found on the [FastAPI Documentation here](https://fastapi.tiangolo.com/advanced/custom-request-and-route/)
- Future Considerations
   - This method is clearly a bit of a workaround. In future iterations, this class could be completely reworked into a framework for adding custom middleware solutions that are not restricted to HTTP network traffic.
   - In our application, the value of `DS_SECRET_TOKEN` is static. In future iterations this should be given routes to regenerate new tokens and deprecate compromised or old tokens. Adding this functionality would increase the security of the tokens and decrease the attack vectors that could be exploited in a production server.



## **Producton API Infrastructure**
The infrastructure of the DS API is handled by AWS Elastic Beanstalk Service using Docker containers.

These links were important to learn where to start with `AWS`:
- [The Official labs guide for DS](https://docs.labs.lambdaschool.com/data-science/)
- [A guide to setting up HTTPS on Route 53 (may require APL)](https://docs.labs.lambdaschool.com/guides/aws/elastic-beanstalk/elastic-beanstalk-dns)
- [AWS EBS Dashboard](https://console.aws.amazon.com/elasticbeanstalk/home?region=us-east-1#/environments)

