# Gov_Tracker
**Why:**
Another programmer had an idea to create an auto stock trading script based on the House of Representatives stock trades. 
However, the other programmer gave up on the project with new app releases.

## How It's Made
House of Representatives is required to publish financial disclosure reports to [Clerk](https://disclosures-clerk.house.gov/FinancialDisclosure). 
Each entry on the site is stored as a PDF, making the process of pulling information take an extra step.

**What it Uses:**
- Requests -pulls the pdf from a URL based on XML information
- Lxml -reads the sites given XML file
- PyPDF2 -breaks down the PDF file into a string
- Docker -used to create an easy-to-share work environment
