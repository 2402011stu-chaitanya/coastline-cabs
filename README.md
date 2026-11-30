# Coastline Cabs Goa website

This project follows the supplied Coastline Cabs Goa screenshots. It includes separate pages for Home, Services, Our Cars, About and Contact.

## Open the website
1. Download and extract this ZIP.
2. Open the extracted folder.
3. Double-click `index.html` to open the homepage in Chrome.
4. Use the top navigation to open the other pages.

For local development, you can also open the folder in VS Code and use the Live Server extension.

## What is included
- Desktop and mobile responsive layouts based on your screenshots
- The same green, cream and gold colour scheme
- Matching page structure, headings, service cards, car grid, contact form, destination banner, FAQ and footer
- Vehicle and Goa photos cropped from the screenshots you supplied
- WhatsApp enquiry links using the phone number visible in your design
- Optional Supabase database integration

## WhatsApp booking
The forms open WhatsApp with the enquiry details for +91 83291 32902. The visitor must press Send in WhatsApp. The website does not claim a booking is confirmed; the team confirms it after replying.

## Connect Supabase
1. Create a project at https://supabase.com.
2. In Supabase, open SQL Editor and run `supabase.sql`.
3. Open Project Settings > API.
4. Copy the Project URL and anon/public key.
5. Open `app.js` and replace:
   - `YOUR_SUPABASE_PROJECT_URL`
   - `YOUR_SUPABASE_ANON_KEY`
6. Save and reload the site.
7. Submit a test enquiry and check Table Editor > `enquiries`.

Security:
- Only the anon/public key belongs in browser code.
- Never put the `service_role` key in `app.js`.
- The SQL permits public INSERT only. It does not let visitors read enquiry records.
- Review access and add a secure authenticated admin workflow before building an admin dashboard.

## Business details shown in your design
Phone: +91 83291 32902
Email: hello@coastlinecabsgoa.in
WhatsApp: https://wa.me/918329132902

Please verify these details before publishing. The six car photographs and Goa beach images are cropped from your supplied design screenshots. They are visual references; replace with original full-resolution fleet and destination photos for production quality.
