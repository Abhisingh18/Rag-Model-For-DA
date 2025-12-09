# Render Deployment Guide for RAG Document Analysis System

## 🚀 Quick Deploy to Render

### **Option 1: Deploy Backend (Recommended)**

1. **Go to Render Dashboard**
   - Visit: https://render.com
   - Sign in with GitHub

2. **Create New Web Service**
   - Click "New +" → "Web Service"
   - Connect your GitHub repo: `Rag-Model-For-DA`
   - Select the repository

3. **Configure Backend Service**
   ```
   Name: rag-analysis-backend
   Environment: Node
   Region: Singapore (or closest to you)
   Branch: main
   Root Directory: backend
   Build Command: npm install
   Start Command: npm start
   ```

4. **Add Environment Variables**
   ```
   PORT=5000
   MONGODB_URI=your_mongodb_atlas_uri (optional)
   CLIENT_URL=https://your-frontend-url.vercel.app
   ```

5. **Deploy**
   - Click "Create Web Service"
   - Wait for deployment (2-3 minutes)
   - Copy the backend URL (e.g., `https://rag-analysis-backend.onrender.com`)

---

### **Option 2: Deploy Frontend (Vercel - Recommended)**

1. **Go to Vercel**
   - Visit: https://vercel.com
   - Sign in with GitHub

2. **Import Project**
   - Click "Add New" → "Project"
   - Import `Rag-Model-For-DA` repository

3. **Configure Frontend**
   ```
   Framework Preset: Vite
   Root Directory: frontend
   Build Command: npm run build
   Output Directory: dist
   Install Command: npm install
   ```

4. **Environment Variables**
   ```
   VITE_API_URL=https://rag-analysis-backend.onrender.com
   ```

5. **Deploy**
   - Click "Deploy"
   - Wait for build (1-2 minutes)
   - Get your live URL!

---

## 📋 Pre-Deployment Checklist

### **Backend Updates Needed:**

1. **Update CORS in `backend/server.js`:**
   ```javascript
   app.use(cors({
       origin: [
           'http://localhost:5173',
           'https://your-frontend-url.vercel.app'
       ],
       credentials: true
   }));
   ```

2. **Add `start` script in `backend/package.json`:**
   ```json
   "scripts": {
       "dev": "nodemon server.js",
       "start": "node server.js"
   }
   ```

3. **Create `backend/.env.production`:**
   ```env
   PORT=5000
   MONGODB_URI=mongodb+srv://your-atlas-uri
   CLIENT_URL=https://your-frontend-url.vercel.app
   ```

### **Frontend Updates Needed:**

1. **Create API config in `frontend/src/config.js`:**
   ```javascript
   export const API_URL = import.meta.env.VITE_API_URL || 'http://localhost:5000';
   ```

2. **Update axios calls to use API_URL:**
   ```javascript
   import { API_URL } from './config';
   
   axios.post(`${API_URL}/api/upload`, formData);
   ```

3. **Update `frontend/vite.config.js`:**
   ```javascript
   export default defineConfig({
     plugins: [react()],
     server: {
       proxy: {
         '/api': {
           target: import.meta.env.VITE_API_URL || 'http://localhost:5000',
           changeOrigin: true
         }
       }
     }
   });
   ```

---

## 🔧 Alternative: Deploy Both on Render

### **Backend Service:**
```
Name: rag-backend
Root Directory: backend
Build Command: npm install
Start Command: npm start
```

### **Static Site (Frontend):**
```
Name: rag-frontend
Root Directory: frontend
Build Command: npm run build
Publish Directory: dist
```

---

## 🌐 Recommended Architecture

```
Frontend (Vercel)
    ↓
Backend (Render)
    ↓
MongoDB Atlas (Cloud Database)
```

**Why?**
- ✅ Vercel: Best for React/Vite (fast, free SSL)
- ✅ Render: Good for Node.js backend (free tier)
- ✅ MongoDB Atlas: Free 512MB database

---

## 📝 Environment Variables Summary

### **Backend (Render):**
```env
PORT=5000
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/dbname
CLIENT_URL=https://your-app.vercel.app
NODE_ENV=production
```

### **Frontend (Vercel):**
```env
VITE_API_URL=https://rag-backend.onrender.com
```

---

## 🚨 Important Notes

1. **Free Tier Limitations:**
   - Render free tier: Spins down after 15 min inactivity
   - First request after spin-down: 30-60 sec delay
   - Vercel: No spin-down, always fast

2. **File Upload Size:**
   - Render free tier: 10MB max
   - Consider upgrading for larger files

3. **MongoDB:**
   - Use MongoDB Atlas (free tier: 512MB)
   - Don't use local MongoDB in production

4. **CORS:**
   - Must whitelist your frontend URL
   - Update after deployment

---

## ✅ Testing After Deployment

1. **Backend Health Check:**
   ```
   https://your-backend.onrender.com/
   ```
   Should return: "RAG Document Analysis API is running"

2. **Frontend:**
   ```
   https://your-app.vercel.app
   ```
   Should load the upload page

3. **Full Flow:**
   - Upload CSV file
   - Check if analysis works
   - Download PDF report
   - Test pie chart interaction

---

## 🔄 Continuous Deployment

Both Render and Vercel auto-deploy on git push:
```bash
git add .
git commit -m "Update"
git push render main
```

Vercel will auto-deploy from GitHub!

---

## 📞 Support

If deployment fails:
1. Check Render/Vercel logs
2. Verify environment variables
3. Check CORS settings
4. Test backend API directly

---

**Ready to deploy! Follow the steps above.** 🚀
