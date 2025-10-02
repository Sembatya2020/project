# EmailJS Setup Guide for Konta Music School

## What is EmailJS?
EmailJS allows your website to send emails directly from the contact form without needing a backend server. It's free for up to 200 emails per month.

## Step 1: Create EmailJS Account

1. **Go to [EmailJS.com](https://www.emailjs.com/)**
2. **Sign up for a free account** using your email
3. **Verify your email address**

## Step 2: Create an Email Service

1. **In EmailJS dashboard, click "Email Services"**
2. **Click "Add New Service"**
3. **Choose your email provider** (Gmail, Outlook, etc.)
4. **Follow the setup instructions** for your email provider
5. **Test the connection** to make sure it works
6. **Copy the Service ID** (you'll need this later)

### For Gmail Setup:
- Use your Gmail address
- For password, use an "App Password" (not your regular Gmail password)
- Enable 2-factor authentication first if needed

## Step 3: Create Email Templates

### Template 1: Contact Form Notification (to you)
1. **Click "Email Templates"** in EmailJS dashboard
2. **Click "Create New Template"**
3. **Set up the template**:
   - **Template Name**: "Contact Form Notification"
   - **Subject**: "New contact from {{from_name}} - {{subject}}"
   - **Content**:
   ```
   Hello,

   You have received a new contact form submission:

   Name: {{from_name}}
   Email: {{from_email}}
   Phone: {{phone}}
   Subject: {{subject}}

   Message:
   {{message}}

   Best regards,
   Konta Music School Website
   ```
4. **Save the template**
5. **Copy the Template ID**

### Template 2: Auto-Reply (to visitor)
1. **Create another template**
2. **Set up**:
   - **Template Name**: "Auto Reply"
   - **Subject**: "Thank you for contacting {{school_name}}"
   - **Content**:
   ```
   Dear {{to_name}},

   Thank you for reaching out to {{school_name}}! We have received your message regarding "{{subject}}" and appreciate your interest.

   We will review your inquiry and respond within 24-48 hours. In the meantime, feel free to explore our website to learn more about our programs and upcoming events.

   If you have any urgent questions, you can also reach us directly at:
   - Phone: +256 753 550 863
   - Email: info@kontaschool.org

   Thank you for your interest in music education!

   Best regards,
   The Konta Music School Team
   ```
3. **Save and copy the Template ID**

## Step 4: Get Your Public Key

1. **Go to "Account" in EmailJS dashboard**
2. **Find your "Public Key"**
3. **Copy it** (starts with something like "user_...")

## Step 5: Update Your Website

1. **Open your `.env` file** in your project
2. **Replace the placeholder values** with your actual EmailJS credentials:

```env
# EmailJS Configuration
VITE_EMAILJS_SERVICE_ID=your_actual_service_id_here
VITE_EMAILJS_TEMPLATE_ID=your_contact_template_id_here  
VITE_EMAILJS_PUBLIC_KEY=your_actual_public_key_here
```

**Example:**
```env
VITE_EMAILJS_SERVICE_ID=service_abc123
VITE_EMAILJS_TEMPLATE_ID=template_xyz789
VITE_EMAILJS_PUBLIC_KEY=user_def456ghi789
```

## Step 6: Test Your Setup

1. **Save your `.env` file**
2. **Restart your development server** (Ctrl+C, then `npm run dev`)
3. **Go to your website's contact page**
4. **Fill out and submit the contact form**
5. **Check your email** to see if you received the notification

## Troubleshooting

### Common Issues:

**1. Emails not sending:**
- Check that all IDs in `.env` are correct
- Make sure you restarted the dev server after updating `.env`
- Verify your email service is properly connected in EmailJS

**2. Gmail authentication errors:**
- Use an App Password instead of your regular password
- Enable 2-factor authentication on your Gmail account
- Make sure "Less secure app access" is enabled (if not using App Password)

**3. Wrong template variables:**
- Make sure template variables match what's being sent from the website
- Check for typos in variable names ({{from_name}}, {{message}}, etc.)

## Free Plan Limits

EmailJS free plan includes:
- **200 emails per month**
- **2 email services**
- **10 email templates**
- **Basic support**

If you need more, consider upgrading to a paid plan.

## Email Template Variables Available

The website sends these variables to EmailJS:
- `{{from_name}}` - Visitor's name
- `{{from_email}}` - Visitor's email
- `{{phone}}` - Visitor's phone number
- `{{subject}}` - Message subject
- `{{message}}` - The actual message
- `{{to_email}}` - Your school's email (hardcoded)

For auto-reply template:
- `{{to_name}}` - Visitor's name
- `{{to_email}}` - Visitor's email
- `{{subject}}` - Their message subject
- `{{school_name}}` - Your school name

## Best Practices

1. **Test regularly** to make sure emails are working
2. **Keep your EmailJS account active** by logging in occasionally
3. **Monitor your email quota** in the EmailJS dashboard
4. **Set up email filters** to organize contact form emails
5. **Respond promptly** to build trust with potential students

## Security Notes

- **Never share your EmailJS credentials publicly**
- **Keep your `.env` file private** (it's already in .gitignore)
- **Regularly check EmailJS logs** for any suspicious activity

---

Once you complete this setup, your contact form will automatically:
✅ Save submissions to your Supabase database
✅ Send you email notifications about new contacts
✅ Send auto-reply emails to visitors
✅ Provide a great user experience for potential students and parents