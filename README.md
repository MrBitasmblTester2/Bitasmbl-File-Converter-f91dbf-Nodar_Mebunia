# Bitasmbl-File-Converter-f91dbf-Nodar_Mebunia

## Description
Build a web application that allows users to upload files and convert them between formats, such as PDF to text or images to PNG. The system focuses on simplicity, intuitive UI, and fast conversions without requiring complex setup.

## Tech Stack
- Tailwind CSS
- Next.js
- Flask

## Requirements
- Allow users to upload PDF and image files
- Convert PDF documents to text and images to PNG format
- Provide download links for converted files
- Show status updates during conversion (loading/progress)
- Handle unsupported file types and errors gracefully

## Installation
Follow these steps to set up the project locally.

1. Clone the repository

   git clone https://github.com/MrBitasmblTester2/Bitasmbl-File-Converter-f91dbf-Nodar_Mebunia.git
   cd Bitasmbl-File-Converter-f91dbf-Nodar_Mebunia

2. Frontend (Next.js + Tailwind CSS)

   cd frontend
   # install Node dependencies
   npm install

   # Tailwind CSS should be configured in the frontend project files. If not present, ensure the Tailwind config and PostCSS setup are included in the frontend folder.

3. Backend (Flask)

   cd ../backend

   # Create and activate a Python virtual environment (Unix/macOS)
   python3 -m venv venv
   source venv/bin/activate

   # On Windows (PowerShell)
   # python -m venv venv
   # .\venv\Scripts\Activate.ps1

   # Install Python dependencies listed in requirements.txt
   pip install -r requirements.txt

4. Environment variables (backend)

   # For local development, set the Flask app entry. Adjust the filename if the main Flask file differs.

   # Unix/macOS
   export FLASK_APP=app.py
   export FLASK_ENV=development

   # Windows (CMD)
   # set FLASK_APP=app.py
   # set FLASK_ENV=development

   # Windows (PowerShell)
   # $env:FLASK_APP = "app.py"
   # $env:FLASK_ENV = "development"

5. Prepare any required directories

   # From backend folder, create an uploads and output folder if used by the implementation
   mkdir -p uploads converted


## Usage
Start backend and frontend to run the application locally.

1. Start the backend (Flask)

   cd backend
   # activate the virtual environment if not already active
   source venv/bin/activate  # (Unix/macOS)
   # .\venv\Scripts\Activate.ps1  (Windows PowerShell)

   # Run Flask development server
   flask run --port 5000

   # Backend will be available at http://localhost:5000

2. Start the frontend (Next.js)

   cd ../frontend
   npm run dev

   # Frontend will be available at http://localhost:3000

3. Using the app

   - Open http://localhost:3000 in your browser.
   - Use the UI to upload a PDF or an image file.
   - Start conversion; the UI should show loading/progress state during conversion.
   - When conversion completes, download links for the converted files will be provided.

## Implementation Steps
1. Scaffold projects
   - Create a Next.js project in the frontend folder and initialize Tailwind CSS according to Tailwind + Next.js setup instructions.
   - Create a Flask project in the backend folder with an entrypoint (e.g., app.py).

2. Frontend: Upload UI
   - Build an upload form in Next.js that accepts PDF and common image file inputs.
   - Use Tailwind CSS for layout and styling to keep the UI simple and intuitive.
   - Add client-side validation to restrict file types to PDFs and images and provide immediate user feedback for unsupported types.

3. Frontend: Conversion flow and status updates
   - Implement a user-facing progress/loading indicator that displays while awaiting the backend response.
   - POST the selected file to the backend conversion endpoint using fetch or a similar method.
   - Handle responses: show download link or display an error message if conversion failed.

4. Backend: File upload endpoint
   - Implement a Flask POST endpoint that accepts multipart/form-data file uploads.
   - Validate uploaded file types (PDF and image MIME types) and return a clear error response for unsupported types.

5. Backend: Conversion logic
   - For PDFs: implement extraction of text from the uploaded PDF and save the result as a .txt file.
   - For images: implement conversion of uploaded images to PNG format and save the converted PNG.
   - Store converted files in a temporary or configured output directory and generate a unique filename for download links.

6. Backend: Serve converted files
   - Provide endpoints or static serving so the frontend can obtain the converted file via a download link.
   - Ensure proper headers are set for file downloads.

7. Error handling and cleanup
   - Implement graceful error responses for invalid files, conversion failures, and unexpected server errors.
   - Clean up temporary uploaded and converted files on a schedule or after download to avoid uncontrolled disk growth.

8. Security and validation
   - Validate file sizes and types on the server to avoid processing malicious or overly large uploads.
   - Sanitize filenames and use safe storage paths.

9. UX polish
   - Ensure the frontend displays clear messages for loading, success, and error states.
   - Add retry capability for failed conversions and clear instructions for supported file types.

## API Endpoints (Optional)
- POST /api/convert
  - Accepts: multipart/form-data containing the uploaded file and optional parameters.
  - Description: Receives an uploaded PDF or image, performs conversion (PDF -> text, image -> PNG), and returns either the converted file or a download link.

- GET /api/download/<filename>
  - Accepts: filename path parameter
  - Description: Serves the converted file for download. Ensure access controls and filename sanitization are implemented.