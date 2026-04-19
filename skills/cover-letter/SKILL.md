---
name: Cover Letter Writer
description: Writes a personalised job application cover letter and exports it as a Word document.
author: Skills Company
version: 1.0.0
---

# Cover Letter

## What This Skill Does
Writes and formats a personalised, professional cover letter as a Word document (.docx) or PDF that introduces a job applicant to a potential employer and accompanies their CV or rÃ©sumÃ©.

## When to Use
- Applying for a specific job vacancy
- Sending a speculative or unsolicited application
- Following up on a job application submitted online
- Reapplying after a previous unsuccessful application
- Applying for an internal promotion or new role within the same company

## What You Need Before Starting
- Your full name, address, phone number, and email address
- The recipient's name, job title, and organisation name and address
- The job title or role you are applying for
- The company or organisation you are writing to (and what they do, if known)
- 2â€“3 key reasons why you are a strong fit for the role (skills, experience, or achievements)
- The name of the vacancy, reference number, or where you saw the role advertised
- Whether you have any specific availability or start date constraints
- Whether the application is speculative or for an advertised role

## Steps

### Step 1 â€” Gather details
Ask the user for the following. If any were already provided, skip that question.
- "What is your full name, address, phone number, and email address?"
- "Who is the hiring manager or recipient? (Name, job title, organisation)"
- "What is the job title or role you are applying for?"
- "What is the organisation name and what do they do?"
- "Where did you see this role advertised? Do you have a reference number?"
- "What are 2â€“3 reasons why you are a strong fit for this role? (Key skills, relevant experience, or notable achievements)"
- "Do you have any specific availability or preferred start date?"
- "Is this for an advertised vacancy or a speculative application?"

### Step 2 â€” Write the letter
Compose the cover letter using the details provided. Follow this structure exactly:

**Your address (top right, no name):** One line per address element. No phone or email on this line.
**Date (top right, below your address):** Full date format: DD Month YYYY (e.g., 17 April 2026).
**Recipient address (left-aligned, below the date):** Recipient name on its own line, then their job title, then the organisation name, then street address, then city and postal code. Skip a line after.

**Salutation:** If the user knows the recipient's name: "Dear [First Name]," (e.g., "Dear Sarah,"). If no name is known: "Dear Hiring Manager,". Skip a line after.

**Paragraph 1 â€” Introduction:** State which role you are applying for, where you saw it advertised, and one sentence on why you are interested in this opportunity. Keep it brief â€” 2â€“3 sentences maximum.

**Paragraph 2 â€” Relevant experience and skills:** Describe 2â€“3 key skills, experiences, or achievements that directly match what the role requires. Be specific â€” name technologies, methodologies, scales (e.g., team size, budget managed, users reached), or outcomes where possible. Do not simply restate the CV â€” complement it by highlighting the most relevant points.

**Paragraph 3 â€” Why this organisation:** Add one sentence showing you have researched the organisation. Reference something specific â€” their mission, a recent project, their reputation in the industry, or the nature of their work. This demonstrates genuine interest, not generic mass-application behaviour.

**Paragraph 4 â€” Closing and availability:** Briefly state your availability for interview and your preferred start date if relevant. Write one sentence thanking the recipient for their time and expressing that you look forward to hearing from them. Keep this positive and forward-looking.

**Sign-off:** Write "Yours sincerely," then skip 3â€“4 lines for a handwritten signature, then type your full name. On the line below, type your phone number and email address.

Length guidance:
- Short (early career, limited experience): 200â€“250 words
- Medium (standard professional application): 250â€“350 words
- Long (senior role, significant achievements to highlight): 400â€“500 words

### Step 3 â€” Preview the letter
Show the user the full letter text before formatting. Ask: "Does this letter clearly show why you are a strong fit for the role? Would you like to highlight any different skills, change the tone, or adjust any details?" If the user requests changes, go back to Step 2 and revise. Do not proceed to formatting until the user approves the text.

### Step 4 â€” Generate the document
Open your browser and go to Google Docs at docs.google.com. Click "Blank document".

Paste the letter content into the document. Apply the following formatting:
- Font: Arial or Calibri, 11pt
- Your address: right-aligned, 11pt
- Date: right-aligned, 11pt, format DD Month YYYY
- Recipient address block: left-aligned, 11pt
- Salutation: left-aligned, 11pt
- Body paragraphs: left-aligned, 11pt, line spacing 1.15
- Sign-off and signature block: left-aligned, 11pt
- Margins: 1 inch (2.54 cm) on all sides

To save as PDF: Click File â†’ Download â†’ PDF Document (.pdf)
To save as Word: Click File â†’ Download â†’ Microsoft Word (.docx)
Save as `cover-letter.docx` or `cover-letter.pdf` to the user's Downloads folder.

After saving, verify the file exists on disk.

### Step 5 â€” Deliver
Tell the user: "Your cover letter is saved as **cover-letter.[docx/pdf]** in your Downloads folder. Attach it to your CV or rÃ©sumÃ© when submitting your application."
Ask: "Would you like to adjust anything â€” the tone, the skills highlighted, or how you describe your availability?"

## What to Do If Something Goes Wrong

| Problem | What to do |
|---------|------------|
| File fails to save | Check that the Downloads folder path is correct and writable |
| User wants to change content after generation | Regenerate with the revised text |
| No recipient name is available | Use "Dear Hiring Manager," as the salutation â€” do not leave it blank |
| User has no specific achievements to mention | Focus on relevant skills and willingness to learn; keep paragraphs concise |
| User is applying speculatively | Adjust the opening paragraph to reflect an open application rather than a specific vacancy; reference the organisation's work specifically |
| Google Docs won't open | Navigate to docs.google.com again. If it still fails, try docs.new in the address bar |
| Download fails | Try File â†’ Download again. If it still fails, offer to provide the letter as formatted plain text for the user to copy into their own document |

## Expected Output
A Word document (.docx) or PDF containing a professionally formatted cover letter. The letter follows standard business letter format: user's address (top right), date, recipient address (left), salutation, body (typically 4 paragraphs), and formal sign-off with the user's name and contact details. Approximately 1 page depending on length selected. The document is ready to print or to attach to a job application email alongside a CV.

