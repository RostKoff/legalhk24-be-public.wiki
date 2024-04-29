# In-depth explanation
In this section, we will explain the application workflow and other essential stuff in detail. 
For clarity, let us divide the application into 6 components.
## Cloud Storage 
This component is made up of 2 classes:
- **StorageService class** manages access to the files saved in the Google Cloud storage (we used PDF files for tests). The **getFile() method** transforms the file [Blob](https://cloud.google.com/java/docs/reference/google-cloud-storage/2.34.0/com.google.cloud.storage.Blob) retrieved from the cloud storage into a **FileDto object** which contains the content of the document and its type. 
- **StorageServiceSettings class** contains the storage settings (bucket name only at the moment) and is used by **StorageService class**. 
## Document AI Service
This component consists of 3 classes:
- **DocumentAIService class** processes the document retrieved from the storage. **parseDocument() method** applies OCR processing to the **FileDto object** and returns the document content as a String variable.
- **DocumentAIServiceSettings class** contains the DocumentAI processor settings: processor ID, location of the processor and project ID. This class is used by **DocumentAIService class**.
- **DocumentAIController class** connects the 2 services (Storage and DocumentAI) and gets the plain text of a specified document. The **getText() method** takes 1 argument [BlobId](https://cloud.google.com/java/docs/reference/google-cloud-storage/2.34.0/com.google.cloud.storage.Blob) and returns the document text as a String.

## Prompt Holder and helpers
This component consists of a few classes:

**PromptHolder class** contains the prompts and methods needed for Open AI GPT. 
- **getDocumentAnalysis() method** takes the document text as a String and inserts it into the first GPT prompt to extract all the necessary info from the document.
- **determineDocumentType() method** defined in the **TemplateCheckHelper class** determines the document type (4 possible values: **pozew**, **odpowiedź na pozew**, **opinia biegłego** and **NOTYPE** if does not match any other defined in **DoctypeEnum**) based on the result of the 1st OpenAI GPT prompt.
- **getDocumentPattern() method** returns a part of the prompt as a String based on the result of **determineDocumentType() method**.
- **getJsonPrompt() method** returns the final prompt which is later fed into the GPT. The purpose of it is to generate a JSON based on the result of the 1st prompt and its type.
## DTO objects
Here is the list of all DTOs used in an application in case you’re confused and lost (so was I writing this section tbh):
- **ChatConfigDto** – contains the settings for Open AI GPT and is used in **OpenAIService class**.
- **ChatResponseDto** – stores response to Open AI GPT prompt.
- **DataRawDto** – contains all the info which is later used by Open AI GPT to generate a prompt successfully. Used in **OpenAIService class**(**sendPrompt() method**). 
- **DoctypeEnum** – stores the document types which are used in prompt construction.
- **FileDto** – contains the file content and its type when it is extracted from the cloud storage.
- **PromptDto** – contains the prompt text itself and user role for Open AI GPT. Used in **OrchestratorService class**.
## Open AI Service
The Open AI component is spread amongst 2 classes.
- **OpenAIService class** sends requests to the GPT and retrieves its response as a **ChatResponseDto object**. 
- **OpenAIServiceSettings class** contains the settings for the GPT engine, API endpoints and API key.
## Orchestrator
This component binds all other components together and makes everything work.
- **OrchestratorService class** contains all the services and components needed and runs the workflow in **getDocumentSummary() method**.
- **OrchestratorController class** contains the **OrchestratorService** and launches the workflow.
As a result, you get the final JSON with all the info you need.

So, that’s it.