# 🚀 Setup Guide - Simple Blog Generator

Complete setup instructions to get your AI-powered blog generator running in minutes.

## 📋 Prerequisites

Before you start, make sure you have:

- ✅ A modern web browser (Chrome, Firefox, Safari, Edge)
- ✅ OpenAI API key with GPT-4 access
- ✅ WordPress website with REST API enabled
- ✅ WordPress user account with post creation permissions

## 🔑 Step 1: Get Your OpenAI API Key

1. **Visit** [OpenAI Platform](https://platform.openai.com/api-keys)
2. **Sign in** or create an account
3. **Click** "Create new secret key"
4. **Copy** the key (starts with `sk-...`)
5. **Save** it securely - you'll need it in the next step

> **Note**: You need GPT-4 access. If you don't have it, you may need to add billing to your OpenAI account.

## 🌐 Step 2: WordPress Setup

### Enable REST API
1. **Log in** to your WordPress admin
2. **Go to** Settings → Permalinks
3. **Select** any option other than "Plain"
4. **Save** changes

### Create App Password
1. **Go to** Users → Profile
2. **Scroll down** to "Application Passwords"
3. **Enter** a name (e.g., "Blog Generator")
4. **Click** "Add New Application Password"
5. **Copy** the generated password

### Verify Permissions
1. **Ensure** your user has the "Author" or "Editor" role
2. **Check** that you can create posts manually
3. **Verify** you can upload media

## 📁 Step 3: Download & Setup

1. **Download** `simple-blog-generator.html`
2. **Place** it in a folder on your computer
3. **Double-click** to open in your browser
4. **You should see** the blog generator interface

## ⚙️ Step 4: Configure API Keys

1. **Click** the "⚙️ API Configuration" tab
2. **Enter** your OpenAI API key in the first field
3. **Enter** your WordPress site URL (e.g., `https://yoursite.com`)
4. **Enter** your WordPress username
5. **Enter** your WordPress app password
6. **Click** "💾 Save Configuration"

## 🎭 Step 5: Customize Your Voice

1. **Click** the "🎭 Voice & Personality" tab
2. **Choose** your writing style (coach, mentor, friend, expert)
3. **Select** your preferred tone (confident, vulnerable, encouraging, direct)
4. **Add** your signature phrases (one per line)
5. **Pick** your approach (storytelling, practical, philosophical, case-study)
6. **Set** your formality level (casual, professional, mixed)
7. **Click** "💾 Save Voice Settings"

## 🧪 Step 6: Test Your Setup

1. **Go back** to the "✍️ Generate Content" tab
2. **Enter** a simple topic (e.g., "Getting started with blogging")
3. **Select** "📝 Create as Draft" (safer for testing)
4. **Click** "🚀 Generate & Create"
5. **Watch** the progress indicators
6. **Check** your WordPress drafts for the new post

## ✅ Step 7: Verify Success

### Check WordPress
- **Drafts**: Look for your new post in WordPress admin
- **Content**: Verify the post has proper formatting
- **Image**: Check that a featured image was generated
- **Categories/Tags**: Confirm taxonomies were created

### Check the Generator
- **Status**: Should show success message
- **Topic field**: Should be cleared for next use
- **Console**: Check browser console for any errors

## 🚨 Troubleshooting

### Common Issues & Solutions

#### "WordPress API Error: Sorry, you are not allowed to create posts"
- **Solution**: Check your user role and app password
- **Verify**: You can create posts manually in WordPress
- **Check**: App password was copied correctly

#### "OpenAI API Error: Invalid API key"
- **Solution**: Verify your API key starts with `sk-`
- **Check**: You have sufficient credits in your OpenAI account
- **Verify**: The key was copied without extra spaces

#### "No image appearing"
- **Solution**: Check your WordPress user has media upload permissions
- **Verify**: Your hosting allows image uploads
- **Check**: Browser console for upload errors

#### "Categories/Tags not working"
- **Solution**: Ensure your WordPress user can create taxonomies
- **Check**: REST API is properly enabled
- **Verify**: Permalinks are not set to "Plain"

### Still Having Issues?

1. **Check** browser console for error messages
2. **Verify** all credentials are correct
3. **Test** WordPress REST API manually
4. **Ensure** your hosting supports the required features

## 🎯 Next Steps

Once everything is working:

1. **Experiment** with different voice settings
2. **Try** various blog topics
3. **Customize** the AI prompt if needed
4. **Share** with your team or community
5. **Consider** publishing as draft first, then reviewing

## 💡 Pro Tips

- **Start with drafts** until you're confident in the output
- **Save your voice settings** - they'll be remembered
- **Use specific topics** for better AI generation
- **Review posts** before publishing for best results
- **Keep your API keys secure** - don't share them

---

**Need help?** Check the troubleshooting section above or create an issue in the repository.
