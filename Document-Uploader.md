The document uploader allows a user to upload papers for the music conference. It is hosted directly at the root url and is the first page users see. This is the primary way for people to upload and submit their papers for the conference.

## Frontend - public/index.html, public/source.js

All required input fields have validation. Input changes are reflected via a live preview.

An "upload abstract for preview" button makes a POST request to the backend. The body of the request is a FormData object with a single docx file labeled 'abstract'. The request returns the abstract HTML, which is shown in the live preview.

The SUBMIT PAPER button makes a POST request to the backend. The body is a FormData object with all of the input fields. 
Successful paper submission will upload the abstract and generate HTML, upload any optional supplementary materials, and create a record in the database for the paper. 

## Backend - src/index.js

### POST /api/papers
Parses uploaded files with Multer. 

Generates HTML from a docx file using Pandoc.

Creates a record in the database for the paper. Creates records for all authors. Creates records for supplementary materials, if applicable. 

Creates a YAML file for the paper. 

### POST /api/papers/abstract
Parses uploaded abstract with Multer.

Generates HTML from a docx file using Pandoc. 

Deletes temporary files and returns the abstract HTML. 

