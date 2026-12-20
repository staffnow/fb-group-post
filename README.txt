STAFF NOW — FACEBOOK GROUP POSTING WORKSPACE

FILES
- index.html: Facebook Group Posting interface and prompt generator.
- config.js: Browser-safe Supabase project URL and publishable key.
- keywords.json: Complete 337-keyword inventory in standalone JSON format.

KEYWORD INVENTORY
The application currently uses the keyword inventory embedded in index.html
so it can claim keywords without an additional network request or file fetch.
The standalone keywords.json is included as the separate source/backup copy.
Keep both copies synchronized if you update the keyword inventory later.

SETUP
1. Keep index.html and config.js in the same folder.
2. Upload both files together to your static website host.
3. Keep keywords.json with the project as the separate inventory file.
4. Open the deployed index.html page.

SUPABASE
The interface uses the existing Supabase project configured in config.js and
the existing RPC functions forum_keyword_stats() and claim_forum_keyword().
The legacy RPC names are retained for compatibility with the existing database.
No new database, tables, or migrations are included or required for this package.

SECURITY
config.js contains a browser-safe publishable key. Never replace it with a
Supabase service_role key or any secret key.

USING THE GENERATED PROMPT IN CHATGPT OR GEMINI
1. Claim a keyword, then enter the Facebook Group URL in the prompt section.
2. Optionally add the post angle and paste the group's rules or audience notes.
3. Click Generate Facebook Post Prompt.
4. When the prompt appears, click Copy Prompt.
5. Click Open ChatGPT or Open Gemini. In the new tab, start a chat, paste the
   copied prompt into the message box, and send it.
6. Review the AI's group-fit assessment and draft. If the AI cannot access the
   group or verify its rules, paste the rules into the chat and request a revision.
7. Verify all company names, locations, job details, and factual claims. Edit the
   final post for the group and publish manually only if the rules allow it.

The Open ChatGPT and Open Gemini buttons only open those services; they do not
automatically transfer or submit the prompt. Copy and paste it yourself. The
workspace does not connect to Facebook or publish posts automatically.
