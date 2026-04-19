---
name: Resignation Letter Writer
description: Writes a professional resignation letter and exports it as a Word document.
author: Skills Company
version: 1.0.0
---

# Resignation Letter

## What This Skill Does
Writes and formats a professional, courteous resignation letter as a Word document (.docx) or PDF that formally notifies an employer of a decision to leave a position.

## When to Use
- Leaving a current job voluntarily
- Resigning from a role to pursue a new opportunity
- Stepping down from a position or committee
- Leaving on good terms after accepting a counteroffer (if applicable)
- Formally documenting a decision to leave for HR or HR records

## What You Need Before Starting
- Your full name, job title, and the organisation you are leaving
- Your manager's name and job title (or "my manager" if name is unknown)
- Your intended last working day (typically 2 weeks' notice, or as per your contract)
- Whether you have a specific reason for leaving (optional â€” keep positive if shared)
- Whether you would like to offer to help with the transition
- Whether you want to express gratitude or keep the letter purely factual
- Your personal email address and phone number (for the signature block)

## Steps

### Step 1 â€” Gather details
Ask the user for the following. If any were already provided, skip that question.
- "What is your full name and your current job title?"
- "What is the organisation name you are resigning from?"
- "Who is your manager? (Name and job title, or just 'my manager')"
- "What is your intended last working day?"
- "Do you have a reason for leaving you would like to include? (Optional â€” keep it professional and positive if shared)"
- "Would you like to offer to help with the transition or handover?"
- "Do you want to include a thank-you note for the opportunity?"
- "What is your personal email address and phone number for the signature block?"

### Step 2 â€” Write the letter
Compose the resignation letter using the details provided. Follow this structure exactly:

**Your address (top right, no name):** One line per address element. No phone or email on this line.
**Date (top right, below your address):** Full date format: DD Month YYYY (e.g., 17 April 2026).
**Recipient address (left-aligned, below the date):** Manager's name on its own line, then their job title, then the organisation name, then street address, then city and postal code. Skip a line after.

**Subject line:** Write "Resignation â€” [Your Full Name], [Job Title]" in bold. Bold this line. Skip a line after.

**Salutation:** Write "Dear [Manager's first name or 'Manager']," (e.g., "Dear James," or "Dear Manager,"). Skip a line after.

**Paragraph 1 â€” Notice:** State clearly that you are resigning from your position as [job title], and that your last working day will be [date]. Reference the notice period required by your contract. Keep this direct and unambiguous.

**Paragraph 2 â€” Reason (optional):** If the user has provided a reason for leaving, include one brief, positive sentence here. Examples: "I have accepted an exciting new opportunity that aligns with my career goals." or "I am relocating to [city/region]." Avoid negative language about the organisation, manager, or colleagues. If no reason is provided, omit this paragraph entirely.

**Paragraph 3 â€” Gratitude and transition (optional):** If the user wants to express thanks, write one brief sentence acknowledging the opportunity, the team, or what you have learned. If the user wants to offer help with the transition, add one sentence: "I am happy to assist with handover during my notice period to ensure a smooth transition." Keep both optional elements brief â€” this paragraph should not exceed 2 sentences total. If the user prefers a purely factual letter, skip both elements.

**Paragraph 4 â€” Closing:** Write one sentence to formally close the letter. Example: "I wish the organisation and the team continued success." Or simply: "Thank you for the opportunity, and I look forward to staying in touch." Skip a line after.

**Sign-off:** Write "Yours sincerely," then skip 3â€“4 lines for a handwritten signature, then type your full name. On the line below, type your job title. On the next line, type your personal email address and phone number.

Length guidance:
- Short (minimal detail, straightforward departure): 120â€“180 words
- Medium (includes reason and/or transition offer): 180â€“250 words
- Long (senior role, detailed gratitude and transition plan): 280â€“350 words

### Step 3 â€” Preview the letter
Show the user the full letter text before formatting. Ask: "Does this letter clearly state your intention to leave and your last day? Is the tone professional and positive? Would you like any changes?" If the user requests changes, go back to Step 2 and revise. Do not proceed to formatting until the user approves the text.

### Step 4 â€” Generate the document
Open your browser and go to Google Docs at docs.google.com. Click "Blank document".

Paste the letter content into the document. Apply the following formatting:
- Font: Times New Roman or Arial, 12pt
- Your address: right-aligned, 12pt
- Date: right-aligned, 12pt, format DD Month YYYY
- Recipient address block: left-aligned, 12pt
- Subject line: left-aligned, 12pt, bold
- Salutation: left-aligned, 12pt
- Body paragraphs: left-aligned, 12pt, line spacing 1.15
- Sign-off and signature block: left-aligned, 12pt
- Margins: 1 inch (2.54 cm) on all sides

To save as PDF: Click File â†’ Download â†’ PDF Document (.pdf)
To save as Word: Click File â†’ Download â†’ Microsoft Word (.docx)
Save as `resignation-letter.docx` or `resignation-letter.pdf` to the user's Downloads folder.

After saving, verify the file exists on disk.

### Step 5 â€” Deliver
Tell the user: "Your resignation letter is saved as **resignation-letter.[docx/pdf]** in your Downloads folder. Review it carefully before sending it to your manager â€” once sent, it is a formal record of your notice. Print and sign it, or send it as a PDF attachment to your manager's work email."
Ask: "Would you like to adjust anything â€” the tone, the reason, or how you have framed the transition offer?"

## What to Do If Something Goes Wrong

| Problem | What to do |
|---------|------------|
| File fails to save | Check that the Downloads folder path is correct and writable |
| User wants to change content after generation | Regenerate with the revised text |
| User's notice period is longer than standard | Adjust the last working day accordingly; the letter should reflect what is in the employment contract |
| User does not want to give a reason | Omit the reason paragraph entirely â€” a resignation letter does not require an explanation |
| User wants to resign immediately | Advise the user that this may have contractual implications (e.g., breach of notice period); the letter will still be written, but the user should confirm with their contract or HR first |
| Manager's name is unknown | Use "Dear [Manager's job title]," (e.g., "Dear Operations Manager,") â€” do not leave the salutation blank |
| User wants to include a CC to HR | After generating, advise the user to CC their HR contact when they send the signed letter to their manager |
| Google Docs won't open | Navigate to docs.google.com again. If it still fails, try docs.new in the address bar |
| Download fails | Try File â†’ Download again. If it still fails, offer to provide the letter as formatted plain text for the user to copy into their own document |

## Expected Output
A Word document (.docx) or PDF containing a professionally formatted resignation letter. The letter follows standard business letter format: your address (top right), date, manager's address (left), subject line (bold), salutation, body (typically 3â€“4 paragraphs), and formal sign-off with your name, title, and personal contact details. Approximately 1 page depending on length selected. The document is ready to print, sign by hand, and hand-deliver or send by email to your manager.
