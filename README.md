# 💕 Test de Fidélité

## 📝 Description
Le **Test de Fidélité** est un site web interactif qui permet aux utilisateurs de découvrir leur niveau de fidélité à travers un questionnaire simple et rapide.  
Les réponses sont envoyées automatiquement par **EmailJS**.  
Le site offre une **expérience fluide**, **moderne** et **responsive**, accessible sur tout type d’appareil.

---

## 🚀 Fonctionnalités principales
- Formulaire d’inscription (nom, email, téléphone, âge, sexe)  
- Questionnaire à choix multiples (5 questions + commentaires libres)  
- Barre de progression dynamique  
- Envoi automatique des réponses par **EmailJS**  
- Message de confirmation après soumission  
- Design responsive et animations fluides  

---

## 🧩 Technologies utilisées
| Technologie | Rôle |
|--------------|------|
| **HTML5** | Structure du site |
| **CSS3** | Design et mise en page |
| **JavaScript (ES6)** | Logique et envoi des données |
| **EmailJS** | Envoi des réponses par mail |
| **Google Fonts (Segoe UI)** | Police lisible et moderne |

---

## ⚙️ Installation locale
1. Clone le dépôt :
   ```bash
   git clone https://github.com/ton-nom-utilisateur/test-de-fidelite.git
   ```
2. Ouvre le dossier :
   ```bash
   cd test-de-fidelite
   ```
3. Lance le site :
   - Ouvre `index.html` dans ton navigateur  
   *(aucune installation supplémentaire requise)*

---

## 🔑 Configuration EmailJS
1. Crée un compte sur [EmailJS](https://www.emailjs.com/).  
2. Crée un **service d’email** et un **template**.  
3. Copie les identifiants suivants :
   - `service_id`  
   - `template_id`  
   - `public_key`  
4. Remplace-les dans ton script :
   ```js
   emailjs.init("TA_CLE_PUBLIQUE");
   emailjs.send("service_xxx", "template_xxx", templateParams);
   ```

---

## 🧠 Auteur
👨‍💻 **Haniel Djeble**  
Développeur web & créateur du projet **Test de Fidélité**

---

## 📄 Licence
Projet sous licence **MIT**.  
Tu peux le modifier, le partager et l’utiliser librement à des fins personnelles ou éducatives.

---

### 🌐 Lien du projet
👉 *(Ajoute ici le lien vers ton site une fois hébergé, par exemple GitHub Pages ou Netlify)*
