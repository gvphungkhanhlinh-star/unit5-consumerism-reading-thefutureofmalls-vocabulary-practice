# Unit 5: Consumerism - Vocabulary Practice App

An interactive, three-level vocabulary learning application designed for IELTS Mindset 1 - Unit 5 Consumerism reading comprehension and vocabulary practice.

## 📱 Features

### **For Students**

#### Level 1: Flashcards 🎴
- Interactive flashcards with 22 vocabulary words and phrases
- Flip animation to reveal meanings and examples
- Mark cards as "Mastered" ✓ or "Needs Work" ✗
- **Progress requirement**: Must master ALL cards to advance
- Visual progress bar showing mastery percentage
- Completion celebration message

#### Level 2: Practice Exercises ✏️
- **Exercise 1**: 5 fill-in-the-blank questions (1 mark each)
- **Exercise 2**: 13 multiple-choice questions (1 mark each)
- Real-time answer validation
- **Progress requirement**: Minimum 90% score required to advance
- Detailed feedback showing correct answers
- Unlimited retry attempts
- Total: 18 marks possible

#### Level 3: Reading Comprehension 📖
- 5 reading passages from the original materials
- Each passage has fill-in-the-blank questions
- **Progress requirement**: 100% correct on ALL passages required
- Word count limits for answers (max 2 words per blank)
- Sequential passage unlocking
- **Progress requirement**: Must complete all 5 passages to finish

### **For Teachers** 👨‍🏫

#### Password-Protected Dashboard
- **Login**: Select "Teacher" role → Enter password (`teacher123`)
- **Leaderboard Display**:
  - Student rankings by completion status
  - Level 1: Vocabulary mastery count
  - Level 2: Percentage score
  - Level 3: Completion status
  - Overall progress status
  
#### Data Management
- Real-time student progress tracking
- CSV export functionality
- Student attempt history
- Automatic data persistence

## 🎯 Learning Objectives

Students will:
- Learn 22 key vocabulary words related to consumerism and malls
- Practice vocabulary through multiple engagement methods
- Understand context through reading comprehension
- Demonstrate mastery through progressive levels
- Build confidence with immediate feedback

## 🔧 Technical Details

### Technology Stack
- **Frontend**: HTML5, CSS3, JavaScript (Vanilla)
- **Storage**: Browser LocalStorage API
- **Responsive**: Mobile, tablet, and desktop compatible
- **No Backend Required**: Fully client-side application

### Browser Compatibility
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📊 Data Structure

### Student Profile
```javascript
{
    name: "Student Name",
    role: "student",
    level1: { mastered: 0-22, total: 22, completed: false },
    level2: { score: 0-100, completed: false, attempts: 0 },
    level3: { completed: false, passages: { 0-4: boolean } }
}
```

### Vocabulary Record
- 22 vocabulary items with:
  - Word/Phrase
  - Simple meaning
  - Example sentence

### Level 2 Exercises
- **Exercise 1**: 5 fill-in-the-blank questions
- **Exercise 2**: 13 multiple-choice questions
- Total scoring: 18 marks (90% = 16.2+ marks needed)

### Level 3 Passages
- Passage 1: The History and Future of Shopping Malls (2 blanks)
- Passage 2: The Global Expansion of Malls (3 blanks)
- Passage 3: Entertainment and Amenities (3 blanks)
- Passage 4: Seasonal Changes and Promotions (3 blanks)
- Passage 5: Environmental Considerations (2 blanks)

## 🚀 Getting Started

### For Students
1. Open `index.html` in a web browser
2. Select "Student" role
3. Enter your name
4. Begin with Level 1 (Flashcards)
5. Progress through levels as you meet requirements

### For Teachers
1. Open `index.html` in a web browser
2. Select "Teacher" role
3. Enter password: `teacher123`
4. View student leaderboard
5. Export data as needed

## 📝 Vocabulary List

| Word/Phrase | Meaning | Example |
|---|---|---|
| hang out | spend time relaxing with friends | Teenagers like to hang out at malls after school. |
| no longer | not anymore | Many malls are no longer popular. |
| keep sth alive | help something continue | New ideas can keep malls alive. |
| adapt | change to fit a new situation | Malls must adapt to online shopping. |
| survive | continue to exist | Some malls may not survive in the future. |
| expand | become larger | Many malls are expanding their entertainment areas. |
| sell electrical items | sell electronic products | Some malls only sell electrical items like phones and TVs. |
| grab a burger | eat a quick burger | Visitors can grab a burger in the food court. |
| entertain | give people fun activities | Modern malls entertain customers with games and cinemas. |
| innovate | create new ideas | Mall owners need to innovate to attract visitors. |
| growing trend | something becoming more popular | Open-air malls are a growing trend. |
| seasonal changes | changes during different times of the year | Malls have seasonal changes like Christmas events. |
| pop-ups | temporary stores/events | Many malls now have pop-ups during festivals. |
| temporary shops | shops open for a short time | Temporary shops sell special products during holidays. |
| promotions | special offers or events | The mall has promotions every weekend. |
| open-air malls | malls with outdoor spaces | Open-air malls use natural light and fresh air. |
| natural features | parts from nature | Trees and waterfalls are natural features in some malls. |
| use sources of heat and light | use natural energy | Future malls may use natural sources of heat and light. |
| creative innovations | new and imaginative ideas | Virtual shopping is one of the mall's creative innovations. |
| go from strength to strength | become more successful | With new technology, malls may go from strength to strength. |
| find bargains | find cheap products | Customers visit malls to find bargains. |
| virtual malls | online shopping malls | People may shop in virtual malls in the future. |

## 🎨 User Interface

### Color Scheme
- **Primary Gradient**: Purple (#667eea) to Pink (#764ba2)
- **Success**: Green (#84fab0)
- **Error**: Red (#ff6b6b)
- **Neutral**: Gray (#f8f9fa)

### Interactive Elements
- Smooth animations and transitions
- Responsive progress bars
- Visual feedback for all actions
- Mobile-optimized layout

## 💾 Data Persistence

- All student data saved to browser LocalStorage
- Data persists between sessions
- Teacher can access complete student history
- CSV export for record-keeping

## 🔐 Security Features

- Teacher dashboard protected by password
- Student data organized by name
- No sensitive information stored
- Client-side processing only

## 📋 Requirements

### Student Progression Rules
- **Level 1 → Level 2**: Master ALL 22 vocabulary cards (100% mastery)
- **Level 2 → Level 3**: Score minimum 90% on exercises (≥16.2 marks out of 18)
- **Level 3 Completion**: Score 100% on ALL 5 reading passages

### Scoring System
- Level 1: Checkbox-based (mastered/needs work)
- Level 2: 18 total marks (Exercise 1: 5 marks, Exercise 2: 13 marks)
- Level 3: 100% accuracy required per passage

## 🔄 Customization

To modify settings:
1. **Change Teacher Password**: Edit `TEACHER_PASSWORD` in `data.js`
2. **Add/Remove Vocabulary**: Update `vocabulary` array in `data.js`
3. **Modify Exercises**: Update `level2Exercises` in `data.js`
4. **Change Passages**: Update `readingPassages` in `data.js`

## 📞 Support

For issues or questions:
- Check browser console for error messages
- Ensure JavaScript is enabled
- Clear browser cache if experiencing issues
- Use modern browser for best compatibility

## 📄 License

Created for educational purposes - IELTS Mindset 1 Unit 5 Consumerism

---

**Version**: 1.0  
**Last Updated**: 2026-05-09  
**Developed for**: English Language Learners (IELTS Preparation)
