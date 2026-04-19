---
name: Formal Business Letter Writer
description: Writes a professional formal business letter and exports it as a Word document.
author: Skills Company
version: 1.0.0
---

# Formal Business Letter

## What This Skill Does
Writes and formats a formal business letter as a Word document (.docx) or PDF that is ready to print or send.

## When to Use
- Writing to a company, organisation, or government department
- Making a formal request or inquiry
- Sending professional correspondence that requires documentation
- Applying for a grant, permit, or official process
- Communicating with someone you do not know personally or professionally

## What You Need Before Starting
- Your full name, job title, and address
- The recipient's full name, job title, and organisation address
- The purpose of the letter
- The key points you want to communicate (2â€“4 bullet points of what to include)
- Any reference number, account number, or file reference that applies
- Whether you prefer a Word document or PDF output
- If responding to a previous letter â€” the date and subject of that letter

## Steps

### Step 1 â€” Gather details
Ask the user for the following. If any were already provided, skip that question.
- "What is your full name, job title, and address?"
- "Who is the letter addressed to? (full name, title, organisation, and address)"
- "What is the purpose of this letter? (e.g. formal inquiry, request for information, application)"
- "What are the 2â€“4 key points you want to make in this letter?"
- "Is there a reference number, account number, or file reference to include?"
- "Are you responding to a previous letter or communication? If so, what was the date and subject?"
- "Do you prefer a Word document or PDF?"

### Step 2 â€” Write the letter
Compose the formal business letter using the details provided. Use this structure:

**Line 1 (sender's address):** User's address only â€” no name. One line per address element. No phone or email here.
**Line 2 (date):** Write the full date in the format DD Month YYYY (e.g., 17 April 2026). Place it two lines below the sender's address, aligned right.
**Line 3 (recipient address):** Recipient's name on its own line, then title on next line, then organisation, then street address, then city/postal code. Skip a line after this.
**Line 4 (subject line â€” optional):** If a reference or subject applies, write: "Re: [subject/reference]". Bold this line. Skip a line after.
**Line 5 (salutation):** Write "Dear [Recipient's last name]," or "Dear Sir or Madam," if the recipient's name is unknown. Italicise the salutation. Skip a line after.
**Opening paragraph:** State the purpose of the letter in 1â€“2 sentences. If referencing a previous letter or conversation, mention it here.
**Body paragraphs (2â€“4 paragraphs):** Expand on each key point. Be specific. Include facts, dates, account numbers, or references where relevant. Each point gets its own paragraph.
**Closing paragraph:** State the desired outcome or next step in 1â€“2 sentences. Thank the recipient if appropriate.
**Line 6 (sign-off):** Write "Yours sincerely," if you know the recipient's name; write "Yours faithfully," if you do not. Skip 3â€“4 lines (for a handwritten signature), then type the user's full name. On the line below the name, type the user's job title.

Length guidance:
- Short (straightforward inquiry): 200â€“300 words
- Medium (standard business letter): 300â€“450 words
- Long (detailed request or multi-point letter): 500â€“700 words

### Step 3 â€” Preview the letter
Before formatting, show the user the full letter text. Ask: "Does this letter say what you want to say? Would you like to adjust anything before formatting?" If changes are requested, go back to Step 2 and revise. Do not proceed to formatting until the user is satisfied.

### Step 4 â€” Generate the document

Open your browser and go to Google Docs at docs.google.com. Click "Blank document".

Paste the letter content into the document. Apply the following formatting:
- Font: Times New Roman or Arial, 12pt
- Sender's address: right-aligned, 12pt
- Date: right-aligned, 12pt, format DD Month YYYY
- Recipient address block: left-aligned, 12pt
- Subject line (Re:): left-aligned, 12pt, bold
- Salutation: left-aligned, 12pt, italic
- Body paragraphs: left-aligned, 12pt, line spacing 1.15
- Sign-off (Yours sincerely/faithfully): left-aligned, 12pt
- Signature name and title: left-aligned, 12pt
- Margins: 1 inch (2.54 cm) on all sides

To save as PDF: Click File â†’ Download â†’ PDF Document (.pdf)
To save as Word: Click File â†’ Download â†’ Microsoft Word (.docx)
Save the file to the user's Downloads folder with a name like `formal-business-letter.pdf` or `formal-business-letter.docx`.

After saving, verify the file exists on disk.

### Step 5 â€” Deliver
Tell the user: "Your formal business letter is saved as **[filename]** in your Downloads folder. It is ready to print or attach to an email."
Ask: "Would you like to change anything â€” the tone, the length, or any of the content?"

## What to Do If Something Goes Wrong

| Problem | What to do |
|---------|------------|
| Google Docs won't open | Navigate to docs.google.com again. If it still fails, try docs.new in the address bar |
| Download fails | Try File â†’ Download again. If it still fails, offer to provide the letter as formatted plain text for the user to copy into their own document |
| User wants to change content after generation | Regenerate with the revised text |
| User does not know the recipient's name | Use "Dear Sir or Madam," and use "Yours faithfully," in the sign-off |
| User needs to attach supporting documents | Advise them to attach any files when sending the email; the letter itself stays as a single clean document |

## Expected Output
A Word document (.docx) or PDF containing a professionally formatted formal business letter. The letter follows standard business letter layout: sender address (top right), date, recipient address (left), optional subject line, salutation, body, and formal sign-off with the user's name and title. Approximately 1â€“2 pages depending on length selected. The document is ready to print or send by email.

