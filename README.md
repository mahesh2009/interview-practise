# MACS Interview Prep - Java Coding Practice Platform

An interactive coding practice platform designed specifically for Dalhousie University's Master of Applied Computer Science (MACS) interview preparation.

## 🚀 Live Demo

Visit: `https://yourusername.github.io/macs-interview-prep`

## ✨ Features

- **13 Essential Problems** - All problems from your target list
- **Interactive Code Editor** - Real-time Java code editing with syntax highlighting
- **Smart Test Cases** - Automatic validation with detailed feedback
- **Progress Tracking** - Visual progress indicators and completion stats
- **Problem Categorization** - Organized by topics (Arrays, Linked Lists, Two Pointers, Sliding Window, Prefix Sum)
- **Hints System** - Step-by-step hints for each problem
- **Responsive Design** - Works on desktop, tablet, and mobile
- **Dark Theme** - Eye-friendly interface for extended coding sessions

## 📋 Problem List

### Arrays & Two Pointers
1. ✅ Remove Duplicates (Easy)
2. ✅ Move Zeros (Easy)
3. ✅ Two Sum Sorted (Easy)
4. ✅ Valid Palindrome (Easy)
5. ✅ Container With Most Water (Medium)

### Linked Lists
6. ✅ Middle of Linked List (Easy)
7. ✅ Remove Nth Node from End (Medium)

### Sliding Window
8. ✅ Subarray Sum - Fixed (Easy)
9. ✅ Find All Anagrams in a String (Medium)
10. ✅ Longest Substring Without Repeating (Medium)
11. ✅ Least Consecutive Cards to Match (Medium)

### Prefix Sum
12. ✅ Prefix Sum (Easy)
13. ✅ Product of Array Except Self (Medium)

## 🎯 How to Use

1. **Select a Problem** - Click on any problem from the sidebar
2. **Read Description** - Study the problem, examples, and hints
3. **Write Code** - Implement your solution in the code editor
4. **Test** - Run test cases to verify your logic
5. **Submit** - Submit for final validation
6. **Track Progress** - See your completion stats in the navbar

## 🛠️ GitHub Pages Deployment

### Option 1: Quick Deploy (Recommended)

1. **Fork this repository** or create a new one
   
2. **Upload the `index.html` file** to your repository

3. **Enable GitHub Pages**:
   - Go to repository Settings
   - Navigate to "Pages" in the sidebar
   - Under "Source", select "Deploy from a branch"
   - Select branch: `main` (or `master`)
   - Select folder: `/ (root)`
   - Click "Save"

4. **Access your site**:
   - Your site will be live at: `https://yourusername.github.io/repository-name`
   - It may take 1-2 minutes for the first deployment

### Option 2: Using Git Commands

```bash
# Create a new repository on GitHub first, then:

# Clone your repository
git clone https://github.com/yourusername/macs-interview-prep.git
cd macs-interview-prep

# Add the index.html file
# (Copy the index.html file to this directory)

# Commit and push
git add index.html
git commit -m "Add MACS interview prep platform"
git push origin main

# Enable GitHub Pages in repository settings
```

### Option 3: GitHub Desktop (GUI)

1. Open GitHub Desktop
2. Create new repository or clone existing one
3. Add `index.html` file to the repository folder
4. Commit changes with a message
5. Push to GitHub
6. Enable Pages in repository settings

## 📁 File Structure

```
macs-interview-prep/
├── index.html          # Complete single-file application
└── README.md          # This file
```

## 🎨 Customization

The platform uses CSS variables for easy theming. Edit these in the `<style>` section:

```css
:root {
    --primary: #3b82f6;           /* Main theme color */
    --success: #10b981;           /* Success indicators */
    --error: #ef4444;             /* Error messages */
    --bg-main: #0a0e1a;          /* Main background */
    --text-primary: #f9fafb;     /* Primary text */
    /* ... more variables ... */
}
```

## 💡 Tips for Interview Prep

1. **Start with Easy Problems** - Build confidence with fundamentals
2. **Understand Patterns** - Focus on Two Pointers and Sliding Window
3. **Practice Explanations** - Verbalize your approach before coding
4. **Time Yourself** - Aim to solve Easy in 10-15 min, Medium in 20-30 min
5. **Review Hints** - Use hints strategically to guide your thinking
6. **Test Edge Cases** - Always consider empty inputs, single elements, etc.

## 🔧 Technical Stack

- **Pure HTML/CSS/JavaScript** - No build process required
- **Single File** - Easy to deploy and share
- **No Dependencies** - Works offline after initial load
- **Responsive Design** - Mobile-friendly interface
- **Font Stack**:
  - IBM Plex Mono (code)
  - Darker Grotesque (headings)
  - Work Sans (body text)

## 🌟 Features in Detail

### Problem Sidebar
- Filterable problem list
- Visual completion indicators
- Difficulty badges
- Active problem highlighting

### Code Editor
- Line numbers
- Syntax highlighting
- Adjustable font size
- Auto-growing text area
- Code reset functionality

### Test Console
- Color-coded output (success/error/info)
- Detailed test case results
- Scrollable output
- Clear visual feedback

### Progress Tracking
- Solved count
- Total problems
- Percentage completion
- Per-problem completion status

## 🐛 Troubleshooting

### GitHub Pages not loading?
- Wait 2-3 minutes after enabling Pages
- Check that `index.html` is in the root directory
- Verify Pages is enabled in Settings > Pages
- Clear browser cache and try incognito mode

### Fonts not loading?
- Ensure you have an internet connection (fonts load from Google Fonts)
- The platform will fall back to system fonts if needed

### Code editor not working?
- Try a different browser (Chrome, Firefox, Safari, Edge)
- Disable browser extensions that might interfere
- Check browser console for JavaScript errors

## 📝 License

Free to use for educational purposes. Created specifically for MACS interview preparation.

## 🤝 Contributing

Found a bug or have a suggestion? Feel free to:
1. Open an issue
2. Submit a pull request
3. Share your feedback

## 🎓 About MACS

This platform is designed for students preparing for the Dalhousie University Master of Applied Computer Science (MACS) admission interview. The problems are carefully selected based on:
- Official MACS interview patterns
- CodeSignal assessment format
- Common data structures and algorithms
- Appropriate difficulty level (Easy to Medium)

## 📚 Additional Resources

- [LeetCode](https://leetcode.com) - More practice problems
- [CodeSignal](https://codesignal.com) - Similar to MACS interview platform
- [Tech Interview Handbook](https://www.techinterviewhandbook.org/) - Interview strategies
- [Dalhousie MACS Program](https://www.dal.ca/academics/programs/graduate/applied-computer-science.html)

## ✅ Next Steps

1. **Deploy to GitHub Pages** using instructions above
2. **Share the link** with fellow MACS applicants
3. **Practice daily** - consistency is key
4. **Track your progress** - celebrate small wins
5. **Good luck** with your MACS interview! 🚀

---

**Created with ❤️ for MACS aspirants**

*Remember: The interview assesses your problem-solving process, not just the final solution. Think aloud, explain your approach, and show your reasoning!*
