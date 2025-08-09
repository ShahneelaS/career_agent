# 🎓 Career Mentor Agent

A multi-agent AI assistant designed to help students explore suitable career paths based on their interests. Built using the OpenAI Agent SDK, this agent system provides step-by-step guidance including career field suggestions, required skills, and relevant job roles.

---

## 📌 What It Does

**Career Mentor Agent** guides students through a personalized career discovery experience using multiple collaborative agents and tool support:

### 🧠 Flow of Interaction

1. **CareerAgent**
   - Takes user interest as input
   - Suggests a relevant career field

2. **SkillAgent**
   - Uses `get_career_roadmap()` tool
   - Returns a roadmap of required skills for the chosen field

3. **JobAgent**
   - Suggests job titles and real-world roles in the selected field

4. **User Prompt Loop**
   - After completing a cycle, the user is asked:
     > _"Do you want to explore another field?"_
   - On "yes", the entire process restarts
   - On "no", the program thanks the user and exits

---

## 🧩 Agents Overview

| Agent       | Role                                         |
|-------------|----------------------------------------------|
| `CareerAgent` | Understands user interest and recommends a career |
| `SkillAgent`  | Shows a skill-building plan using a tool     |
| `JobAgent`    | Shares job titles related to the career       |

---

## 🛠️ Tools Used

- ✅ `OpenAI Agent SDK + Runner`
- ✅ `get_career_roadmap()` tool — provides skill roadmap for selected fields
- ✅ `OpenRouter` API to access models like `gpt-3.5-turbo`
- ✅ `.env` for managing secure API keys

---

## 🔁 Example Interaction

```shell
🎓 Career Mentor Agent

📝 What are your interests? ➡ coding

📌 Suggested Career: Software Engineering

📚 Required Skills: Learn Python, DSA, Web Dev, Github, build Projects.

💼 Possible Jobs: Software Engineer, Backend Developer, Full Stack Developer

🔁 Do you want to explore another field? (yes/no): yes