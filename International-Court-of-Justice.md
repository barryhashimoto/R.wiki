1. Figure out a workflow and write a script for sending an R job thru parallel computation at AWS, Google Cloud, or MS Azure. Slight preference for Azure or Google Cloud since I have free credits to use there. This may be needed for doing the OCR in a reasonable timeframe and will certainly free up CPUs from endless estimation. This will take some tinkering and figuring out.

2. Edit the Clark-Lauderdale scripts to get it running start to finish.

3. Write a script to automatically translate French pdfs read in by OCR using the “fra” dictionary from the R tesseract to English using deepL or Google API. Using either R or python (via reticulate package). This will be a little tricky.

4. Write a smart and general regex script to clean all the OCRed pdfs. I already started this, and it’s probably going to be simpler than I thought it would be after OCRing the documents, because R's tesseract package's OCR model is so clever.
