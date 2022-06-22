Internship Project Dairy 2022	

Problem Statement: 
To parse credit card statement (Transactions & Summary) and give output in a structured format (can be xml, Json, etc.)

[21-03-2022] 

Introduction to Parsing:

     •	Document parsing refers to the process of evaluating a document's data and extracting valuable information from it.
     •	It might be either organized or unorganized.
     •	For example document parsers could extract data from PDFs, CSV files, and Word documents and save it as a JSON file.
     •	Almost all businesses, such as banks, insurance, and airlines, require document parsing. 

[22-03-2022] 

Explored various tools:

     1.TABULA: It is an offline application under Massachusetts Institution of Technology which is used to extract the data from the tables and get the 
       output in desired format. Tabula helps to liberate data tables trapped inside PDF files.

     2.JSVINE PDF PLUMBER: It Plumbs a PDF to obtain comprehensive details on each text character, rectangle, and line. Table extraction and visual 
       debugging are further benefits. Works best with computer-generated PDFs as opposed to scanned PDFs. created with pdfminer.six.

    3.(PDF to Text Poppler Utils): A free software utility package called Poppler is used to produce documents in the Portable Document Format (PDF). 
      Poppler has a number of highly helpful capabilities, including the ability to convert PDF files to TXT, allowing users to leverage Foxtrot’s entire 
      algorithm to quickly and accurately extract information from documents. Portable Document Format (PDF) files are converted to plain text using 
      pdftotext.

    4.DOC PARSER: Docparser helps to automatically extract data that is trapped in PDF documents and once data is parsed by Docparser, it can be directly 
      download it in the preferred file format (Excel, CSV, JSON, or XML).


[23-03-2022] 

Coding Task:

   • Used a variety of Python packages to parse the sentences.
   • Some of them include pypdf2, pypdf4, pdfminer etc.

[24-03-2022]  
 
Basic Parsing of statements using AWS command line:
    
    • Understood how AWS Textract command line works.
    • Used AWS Textract command line to get the key value/pairs from statements

[25-03-2022] 

 Exploration of TABULA in detail:
  
   • Understood how TABULA Works.
   • Deployed code to extract the data from tables.
   • Obtained the output in JSON format, but not entirely correct.

[28-03-2022]

Demonstration and Doubt Session:

  • Faced some problems while executing different tools.
  • Had a discussion about the outputs obtained for various tools.
  • Was told to explore pdf to text from poppler utils.


[29-03-2022]

Introduction to poppler utils and setting up the requirements:

  • A free software utility package called Poppler is used to produce documents in the Portable Document Format (PDF).Portable Document Format (PDF) 
    files are converted to plain text using pdftotext.
  • Poppler has a number of highly helpful capabilities, including the ability to convert PDF files to TXT, allowing users to leverage Foxtrot’s entire 
    algorithm to quickly and accurately extract information from documents
  • Setting up the requirements to use poppler utils.

[30-03-2022]

Doubt Session:

   • Had a doubt on how to access poppler utils package.
   • Had a discussion about the code on pdf to text.

[31-03-2022]

Parsing credit card statements to text file using poppler utils:

 • How to use poppler utils
 • Hands-on coding
 • How to parse pdf files to text files

[01-04-2022 – 04-04-2022]

Conversion of Text File into Json File:

 • Explored Regular expressions.
 • Used Json python library to convert text file into Json output.
 • Got the output in JSON format.

[05-03-2022]

Discussion

 • Had a discussion about the output obtained.
 • Was told to explore Google Document AI.


[06-04-2022 – 07-04-2022]

Understanding Google Document AI:

 • Document AI is a document understanding solution that takes unstructured data (documents, forms, etc.) and makes it simpler to comprehend, analyze, 
   and consume.
 • To assist in developing a scalable, cloud-based document interpretation solution, Document AI leverages machine learning and Google Cloud.
 • Using Document AI, it is possible to :
 • Convert images to text
 • Classify documents
 • Analyze and extract entities


[11-04-2022 – 14 -04-2022]

Setting up the requirements for Google Document AI:

 • Went through some you tube videos on Google Document AI.
 • Setting up virtual environment.
 • Successfully completed the setup.



[18-04-2022 – 20-04-2022]

 • Did some research about Google Document AI.
 • Understood how to use the console. 
 • Understood the basic coding and work flow


[21-04-2022 – 22-04-2022]

 • Tried to execute the logic on various interpreters.


[25-04-2022 – 26-04-2022]

Hands-on with Google Document AI:
 
 • Setting up Google Cloud SDK environment.
 • Successfully executed the logic.
 • Obtained the output on Google Cloud SDK.

[27-04-2022] 

Preparation for Mid-Term Presentation

 • Research and gathering of resources.
 • Started preparing templates.
 • Made flowchart according to the working model.


[28-04-2022]

Preparation of PPT
 
 • Making of ppt.
 • Arranging content into slides.
 • Final touch-up.


[02-05-2022]

Mid-Term-Presentation with Mentor and Manager:
 
 • Presented the mid-term ppt.
 • Took some inputs from manager and mentor.
 • Was asked to explore more about the PDF Plumber.


[03-05-2022 - 06-05-2022]
 
 • Explored more about PDF Plumber.
 • It was mainly used for pdfs containing acroforms.
 • Tried to use different logic to extract the data.


[09-05-2022 – 10-05-2022]

 • Did more research about regular expressions.
 • Learnt about the various features of AWS Textract.


[11-05-2022 – 12-05-2022]

 • Explored few more parsing tools.
 • Did more research about AWS Textract.
 • Explored about the pricing of AWS Textract.



[13-05-2022]

Discussion

 • Had a discussion with the further tasks to be carried out.
 • Had discussion about AWS Textract and to get the output in s3 bucket.


[19-05-2022]

Introduction to AWS Textract:

 • AWS is a ml service that extracts the data from documents.
 • To extract the data it goes beyond simple OCR technique.
 • Utilizing artificial intelligence, it extracts text and structured data from documents, including tables and forms.


[20-05-2022]

Understanding how it works:

 • It is possible to recognize and examine text in single- or multi-page input documents using Amazon Textract.
 • The following activities are supported by Amazon Textract operations.
     i.	Detecting text only. 
     ii. Detecting and analyzing relationships between texts. 
    iii. Detecting and analyzing text in invoices and receipts. 
    iv.	Detecting and analyzing text in government identity documents.
 • In order to handle short, single-page documents quickly, Amazon Textract offers synchronous operations.
 • To handle longer, multipage documents, Amazon Textract additionally offers asynchronous operations.
 • An array of Block objects or an array of Expense Document objects are the outputs of an Amazon Textract operation after it has processed a document. 
 • Both objects have information on things that has been discovered, such as their position on the document and how they relate to other items there.


[23-05-2022 – 24-05-2022]

Creation of AWS Account:

 • Creating S3 bucket.
 • Setting up lambda Function to call the textract. 
 • Creating panda layers.
 • Attaching required policies to call textract.


[25-05-2022 – 26-05-2022]

Understanding how Synchronous API works:

 • When single-page documents are presented as pictures in the JPEG, PNG, PDF, or TIFF formats, Amazon Textract can find and interpret the text in them.
 • The activities are simultaneous, and they produce results very immediately.
 • Document pictures kept on a local file system or in an Amazon S3 bucket are processed by Amazon Textract operations.
 • By utilizing the Document input parameter, the location of the input document is given.
 • The file image for the document may be in the PNG, JPEG, PDF, or TIFF formats. Asynchronous operation results are returned right away and are not 
   saved for later retrieval.


[30-05-2022]

Extraction of information from images using synchronous API:

  • Deployed the logic to extract the data from images using synchronous api.


[31-05-2022]

Extraction of key value/pairs from image:

 • Had problems while executing code to extract key value/pairs.
 • Solved some errors.
 • Successfully obtained the output with key value/pairs.


[01-06-2022]

Understanding how Asynchronous API works:

 • Multipage PDF or TIFF documents that include text may be detected and analyzed using Amazon Textract. This also applies to receipts and invoices.
 • Processing multipage documents is an asynchronous process. Processing huge, multipage documents might benefit from asynchronous document processing.
 • For instance, processing a PDF file with more than 1,000 pages takes some time. 


[02-06-2022] 

Extraction of data from multipage pdfs using Asynchronous API:

 • Deployed the code to extract the information from pdfs.
 • Output obtained using Synchronous API gave better results than the output obtained with Asynchronous API.


[03-06-2022]

Discussion and Demonstration:

 • Showed the output obtained.
 • Had discussion regarding output obtained and changes to be made.
 • Modified the code according to changes.


[06-06-2022 – 07-06-2022]

 • Faced issues while executing the modified code.
 • Solved some.


[08-06-2022]

Doubt Session:

 • Had issues regarding getting the output into s3 bucket.
 • Modified code as in to get the output to s3 bucket. 


[09-06-2022]

 • Successfully executed the modified code as in to get the output into s3 bucket.


[13-06-2022]

Preparation of Final Presentation:

 • Started to make final ppt for presentation.
 • Discussion on what all should be there in final ppt.
 • Created a flow chart demonstrating the work flow of model.


[15-06-2022 – 16-06-2022]

Preparation of Final Presentation:

 • Started to make final ppt for presentation.
 • Created flowchart demonstrating the work flow of the model.
 • Generated and added all the screenshots of the tools explored.
 • Added actual working of the model.
 • Successfully Completed the ppt.


[17-06-2022]

Dry Run Final Presentation and Demo with mentor and manager:

 • Presented the final ppt.
 • Took the inputs regarding changes to be made.
 • Made changes according to the inputs. 

