JUNK REMOVAL DUBAI WEBSITE
==========================

Files
  index.html              Poori website (ek landing page)
  assets/css/style.css    Design (colors, fonts, mobile layout)
  assets/js/config.js     <<< SIRF YE FILE EDIT KARNI HAI (number, email, licence)
  assets/js/main.js       Buttons, WhatsApp form, menu (edit karne ki zaroorat nahi)
  assets/img/             Logo, favicon, share image, aur aapki 2 photos
  robots.txt, sitemap.xml Google ke liye


1. NUMBER LAGANA
   assets/js/config.js kholein aur ye line bharein:
       whatsapp: "971551234567",
   (055 123 4567 ko 971551234567 likhna hai: shuru ka 0 hatao, aage 971, koi + ya space nahi)
   Call ka number alag ho to "call" mein likhein, warna khaali chhor dein.
   Number lagte hi saare Call Now, WhatsApp buttons, form, footer aur Google schema
   khud update ho jayenge, aur peeli "Setup" wali patti gayab ho jayegi.

2. PHOTOS LAGANA (2 jagah khaali hain, "Real jobs, real crew" section mein)
   Apni photos in naam se assets/img/ folder mein daal dein:
       photo-1.jpg   (jaise: truck aur crew)
       photo-2.jpg   (jaise: saaf kiya hua kamra)
   Landscape photo, lagbhag 1200 x 900, 300 KB se kam. Photo khud 4:3 mein fit ho jayegi.
   Neeche likhi caption badalni ho to index.html mein <figcaption> ka text badal dein.

3. CONTACT EMAIL (config.js mein)
   email: "support@junkremovaldubai24.com" support address ke liye set hai.
   IMPORTANT: Hosting/email provider par is naam ka mailbox pehle create aur verify karein.
   Agar company ka doosra official email ho to config.js mein replace kar dein.
   licence, address aur gtmId optional hain.

4. HOSTING PAR UPLOAD
   Ye plain HTML website hai, WordPress ki zaroorat nahi.
   Agar junkremovaldubai24.com par abhi WordPress chal raha hai to pehle poora backup lein,
   aur pehle kisi subfolder ya subdomain par test karein. Phir live karein.

5. LIVE HONE KE BAAD
   Phone par Call Now, WhatsApp aur form ek dafa khud test karein.
   Google Search Console mein sitemap.xml submit karein.


6. EMAIL MARKETING FEATURE (NEW)
   - index.html mein permission-based Email Updates signup section add kiya gaya hai.
   - Subscriber ka name/email/area aur consent checkbox validate hota hai.
   - assets/js/config.js mein email: "your-business-email@example.com" set karein.
   - Demo signup email app kholta hai aur opt-in request aapko bhejne ke liye tayyar karta hai.
   - email-template.html branded welcome email preview hai; is mein logo-mark.svg use hua hai.
   IMPORTANT: Ye static website hai. Automatic mailing list, scheduled campaigns, unsubscribe
   processing, abandoned-enquiry automation aur metrics ke liye Mailchimp/Klaviyo jaisi
   email platform integration aur backend/API setup zaroori hai. Abhi website un features
   ko live/automatic hone ka dawa nahi karti. Consent ke baghair marketing email na bhejein.

7. BRANDED EMAIL TEMPLATE (UPDATED)
   - email-template.html now includes the existing brand banner/logo, contact details,
     and Instagram/Facebook/WhatsApp/Snapchat icon images.
   - Replace social profile URLs and the WhatsApp link with the real company accounts.
   - Contact details currently use the supplied masked placeholders exactly as requested.
   - Upload assets/img/social-*.png to the same website hosting before using the email.
   - For best email-client compatibility, host images publicly and use an email platform
     for unsubscribe links and campaign sending.


8. CUSTOMER SUPPORT SECTION (NEW)
   - Website navigation mein Support link aur footer mein Email support link add hai.
   - Support section mein customer apna naam, reply email, query type aur message enter karta hai.
   - Submit par visitor ka default email app khulta hai aur support inbox ko message ready hota hai.
   - Ye static website hai; form messages server/database mein save nahi hote. Direct website submit,
     ticket numbers, auto-replies aur secure message storage ke liye backend ya form service connect karein.
   - Times New Roman poori website aur welcome email template par apply kiya gaya hai.


LIVE SUPPORT FORM SETUP
-----------------------
The Customer Support form now posts enquiries through FormSubmit (https://formsubmit.co/) to the support mailbox configured in assets/js/config.js. The current configured address is support@junkremovaldubai24.com.

IMPORTANT FIRST-TIME ACTIVATION:
1. Create the support@junkremovaldubai24.com mailbox with your domain/email hosting provider, or change SITE_CONFIG.email to an inbox you control.
2. Upload/deploy this website, then submit one test enquiry from the live website.
3. FormSubmit will send an activation/confirmation email to that inbox. Open it and approve the form. Until this one-time activation is completed, form submissions will not be delivered.
4. Submit another test enquiry and confirm it arrives. Check spam/junk if needed.

FormSubmit is a third-party form delivery service; submitted enquiry details pass through that provider. The static website itself does not store enquiries or provide a private ticket dashboard. Do not collect passwords or sensitive personal data in this form.
