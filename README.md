# ✨ MerlinFashion – AI Hairstyle Recommendation System

MerlinFashion is a **browser-based AI hairstyle recommendation web application** that scans a user’s face in real time and generates **Gemini-style AI hairstyle previews**.  
The system progressively generates hairstyle images **while scanning**, and refines results after capture — all without a backend.

---

## 🚀 Features

- 📸 Live face scanning using device camera  
- 🖼️ Image upload support  
- 🎯 Face shape detection (demo logic)  
  - Oval, Round, Square, Diamond  
- 🤖 AI-style hairstyle generation  
  - Progressive generation during scanning  
  - Refined results after capture  
- 🔄 Real-time preview updates  
- 🌐 Fully frontend-based (no server required)

---

## 🧠 How It Works

1. User allows camera access or uploads an image  
2. Live face scanning starts  
3. During scanning:
   - Camera frames are captured continuously  
   - AI-style transformations generate hairstyle previews  
4. After capture:
   - Final face image is used for refined previews  
5. Best-matched hairstyle is displayed  

> ⚠️ **Note:**  
> This project simulates AI image generation using **live frame processing and visual transformations**.  
> No external AI APIs are used (frontend-only demo).

---

## 🛠️ Technologies Used

- HTML5  
- CSS3  
- JavaScript (Vanilla)  
- WebRTC (Camera Access)  
- Canvas API  
- Git & GitHub  

---

## 📂 Project Structure

```
codex/
│
├── hair.html # Main application file
├── README.md # Documentation
```
## 🎥 Demo Flow

- Click **Use Camera**
- Allow camera permissions
- AI hairstyle images generate **during scanning**
- Click **Capture** to finalize results

---

## 📌 Use Cases

- Fashion & styling platforms  
- Virtual try-on systems  
- AI beauty tech demonstrations  
- Hackathons & academic projects  

---

## 🔮 Future Enhancements

- Real AI image generation (Gemini / OpenAI / Stable Diffusion)  
- Face landmark detection  
- Hairstyle overlay blending  
- Mobile optimization  
- Backend integration  
