<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Multi-Tool Conversion Website with Ads</title>
<style>
  /* Reset and base */
  * {
    box-sizing: border-box;
  }
  body {
    font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
    margin: 0;
    background-color: #f4f6fb;
    color: #222;
    display: flex;
    justify-content: center;
    padding: 20px;
  }
  .container {
    max-width: 700px;
    width: 100%;
    background: #fff;
    border-radius: 10px;
    box-shadow: 0 6px 25px rgba(0,0,0,0.1);
    padding: 30px 35px;
    position: relative;
  }
  h1 {
    text-align: center;
    color: #004aad;
    margin-bottom: 40px;
  }
  h2 {
    color: #004aad;
    border-bottom: 3px solid #004aad;
    padding-bottom: 5px;
    margin-bottom: 25px;
  }
  label {
    display: block;
    margin-bottom: 8px;
    font-weight: 600;
    color: #004aad;
  }
  select, input[type="file"], input[type="number"] {
    width: 100%;
    padding: 12px 15px;
    margin-bottom: 20px;
    border: 2px solid #c0c9de;
    border-radius: 6px;
    font-size: 16px;
    font-weight: 500;
    transition: border-color 0.3s;
  }
  select:focus, input[type="file"]:focus, input[type="number"]:focus {
    outline: none;
    border-color: #004aad;
  }
  .flex-row {
    display: flex;
    gap: 20px;
    margin-bottom: 20px;
  }
  .flex-row input {
    flex: 1;
  }
  button {
    background-color: #004aad;
    color: #fff;
    font-weight: 700;
    font-size: 18px;
    padding: 14px;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    width: 100%;
    transition: background-color 0.3s;
  }
  button:hover {
    background-color: #003080;
  }
  .note {
    font-style: italic;
    font-size: 14px;
    color: #666;
    margin-top: -15px;
    margin-bottom: 20px;
  }
  #conversionInputs > * {
    margin-bottom: 20px;
  }
  #result-container, #pdf-result, #xml-result {
    margin-top: 25px;
    text-align: center;
  }
  #result-container img {
    max-width: 100%;
    border-radius: 10px;
    box-shadow: 0 6px 15px rgba(0,0,0,0.15);
    margin-bottom: 15px;
  }
  #download-link {
    display: inline-block;
    text-decoration: none;
    padding: 14px 28px;
    background: #004aad;
    color: white;
    font-weight: 600;
    border-radius: 10px;
    transition: background-color 0.3s;
  }
  #download-link:hover {
    background-color: #00275f;
  }
  /* Ad and poster styles */
  .ad-banner, .poster-section {
    border: 2px dashed #666;
    border-radius: 10px;
    text-align: center;
    color: #666;
    font-style: italic;
    margin: 25px 0;
    padding: 20px;
  }
  @media (max-width: 480px) {
    .flex-row {
      flex-direction: column;
    }
  }
</style>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
</head>
<body>
  <div class="container">
    <h1>Multi-Tool Conversion Site</h1>

    <!-- Ad Banner Top -->
    <div class="ad-banner" id="topAdBanner">
      Ad Banner Placeholder (Top)
    </div>

    <!-- Conversion Section -->
    <section id="conversion-section">
      <h2>File Conversion Tools</h2>
      <label for="conversionSelect">Select Conversion Type:</label>
      <select id="conversionSelect" onchange="loadConversionInputs()">
        <option value="">-- Choose a conversion --</option>
        <option value="imageToPdf">Image to PDF</option>
        <option value="pdfToXml">PDF to XML</option>
      </select>
      <div id="conversionInputs"></div>
    </section>

    <!-- Poster Section -->
    <div class="poster-section" id="mainPoster">
      Poster Placeholder (You can add branding, promo, or info here)
    </div>

    <!-- Image Size Resizer Section -->
    <section id="imageSizeResizerSection">
      <h2>Image Size Resizer</h2>
      <label for="imageInput">Select an image:</label>
      <input type="file" id="imageInput" accept="image/*" />
      <div class="flex-row">
        <input type="number" id="newWidth" placeholder="Width (px)" min="1" />
        <input type="number" id="newHeight" placeholder="Height (px)" min="1" />
      </div>
      <div class="note">Enter width or height to resize. Aspect ratio automatically preserved.</div>

      <label for="maxFileSize">Target file size:</label>
      <select id="maxFileSize">
        <option value="0">No limit (default quality)</option>
        <option value="100">100 KB</option>
        <option value="300">300 KB</option>
        <option value="500">500 KB</option>
        <option value="1000">1 MB</option>
        <option value="2000">2 MB</option>
      </select>
      <div class="note">Image will be compressed to approximate target size if set.</div>

      <button onclick="resizeImage()">Resize Image</button>
      <div id="result-container"></div>
    </section>

    <!-- Ad Banner Bottom -->
    <div class="ad-banner" id="bottomAdBanner">
      Ad Banner Placeholder (Bottom)
    </div>
  </div>

<script>
  function loadConversionInputs() {
    const conversionType = document.getElementById('conversionSelect').value;
    const container = document.getElementById('conversionInputs');
    container.innerHTML = '';

    if (conversionType === 'imageToPdf') {
      container.innerHTML = `
        <label for="imgToPdfInput">Select images (multiple allowed):</label>
        <input type="file" id="imgToPdfInput" accept="image/*" multiple />
        <button onclick="convertImagesToPDF()">Convert to PDF</button>
        <div id="pdf-result"></div>
      `;
    } else if (conversionType === 'pdfToXml') {
      container.innerHTML = `
        <label for="pdfToXmlInput">Select PDF file:</label>
        <input type="file" id="pdfToXmlInput" accept="application/pdf" />
        <button onclick="convertPdfToXml()">Convert to XML</button>
        <div id="xml-result"></div>
      `;
    }
  }

  async function convertImagesToPDF() {
    const { jsPDF } = window.jspdf;
    const input = document.getElementById('imgToPdfInput');
    const pdfResult = document.getElementById('pdf-result');
    pdfResult.innerHTML = '';

    if (!input || input.files.length === 0) {
      alert('Please select image(s)');
      return;
    }

    const pdf = new jsPDF();

    pdfResult.textContent = 'Processing... Please wait.';

    for (let i = 0; i < input.files.length; i++) {
      const file = input.files[i];
      const imgData = await readFileAsDataURL(file);

      const imgProps = pdf.getImageProperties(imgData);
      const pdfWidth = pdf.internal.pageSize.getWidth();
      const pdfHeight = (imgProps.height * pdfWidth) / imgProps.width;

      if (i > 0) {
        pdf.addPage();
      }
      pdf.addImage(imgData, 'JPEG', 0, 0, pdfWidth, pdfHeight);
    }
    pdf.save('converted.pdf');
    pdfResult.textContent = 'PDF generated successfully!';
  }

  function readFileAsDataURL(file) {
    return new Promise((resolve, reject) => {
      const reader = new FileReader();
      reader.onload = e => resolve(e.target.result);
      reader.onerror = reject;
      reader.readAsDataURL(file);
    });
  }

  function convertPdfToXml() {
    const input = document.getElementById('pdfToXmlInput');
    const xmlResult = document.getElementById('xml-result');
    if (!input || !input.files[0]) {
      alert('Please select a PDF file');
      return;
    }
    xmlResult.textContent = 'PDF to XML conversion functionality will be implemented on the server.';
  }

  async function resizeImage() {
    const input = document.getElementById('imageInput');
    const widthInput = document.getElementById('newWidth').value;
    const heightInput = document.getElementById('newHeight').value;
    const maxFileSize = parseInt(document.getElementById('maxFileSize').value);
    const resultContainer = document.getElementById('result-container');
    resultContainer.innerHTML = '';

    if (!input.files[0]) {
      alert('Please select an image file.');
      return;
    }

    const imgFile = input.files[0];
    const reader = new FileReader();

    reader.onload = function(e) {
      const img = new Image();
      img.onload = function() {
        let targetWidth = parseInt(widthInput);
        let targetHeight = parseInt(heightInput);

        if (targetWidth && !targetHeight) {
          targetHeight = Math.round((img.height / img.width) * targetWidth);
        } else if (targetHeight && !targetWidth) {
          targetWidth = Math.round((img.width / img.height) * targetHeight);
        } else if (!targetWidth && !targetHeight) {
          targetWidth = img.width;
          targetHeight = img.height;
        }

        const canvas = document.createElement('canvas');
        canvas.width = targetWidth;
        canvas.height = targetHeight;
        const ctx = canvas.getContext('2d');
        ctx.drawImage(img, 0, 0, targetWidth, targetHeight);

        if (maxFileSize > 0 && imgFile.type === "image/jpeg") {
          compressToTargetSize(canvas, imgFile.type, maxFileSize, (blob) => {
            createResult(blob, imgFile.name, resultContainer);
          });
        } else {
          canvas.toBlob(function(blob) {
            createResult(blob, imgFile.name, resultContainer);
          }, imgFile.type || 'image/jpeg', 0.9);
        }
      };
      img.src = e.target.result;
    };

    reader.readAsDataURL(imgFile);
  }

  function compressToTargetSize(canvas, mimeType, maxKB, callback) {
    let quality = 0.9;
    function tryCompress() {
      canvas.toBlob(function(blob) {
        if (blob.size / 1024 <= maxKB || quality <= 0.1) {
          callback(blob);
        } else {
          quality -= 0.1;
          tryCompress();
        }
      }, mimeType, quality);
    }
    tryCompress();
  }

  function createResult(blob, originalName, container) {
    const resizedUrl = URL.createObjectURL(blob);
    container.innerHTML = '';

    const preview = document.createElement('img');
    preview.src = resizedUrl;

    const downloadLink = document.createElement('a');
    downloadLink.href = resizedUrl;
    downloadLink.download = `resized_${originalName}`;
    downloadLink.id = 'download-link';
    downloadLink.textContent = `Download Resized Image (${(blob.size/1024).toFixed(1)} KB)`;

    container.appendChild(preview);
    container.appendChild(downloadLink);
  }
</script>
</body>
</html>
