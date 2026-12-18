# Rushikesh weds Priyanka — Royal Wedding Invitation

A portable, dependency-free static website. Contains all photos, generated character artwork, animations and the provided Mangalashtake MP3. No ChatGPT Sites configuration or credentials are needed.

## Local preview
Open public/index.html, or serve it locally:

```bash
python3 -m http.server 8080 --directory public
```

Visit http://localhost:8080.

## GitHub
Create a new private repository named `rushikesh-weds-priyanka` at https://github.com/new. Leave it empty. From this extracted project folder run:

```bash
git init
git add .
git commit -m "Royal wedding invitation"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/rushikesh-weds-priyanka.git
git push -u origin main
```

## Vercel
1. Go to https://vercel.com/new and sign in.
2. Import the new GitHub repository.
3. Choose Framework Preset: Other. Root directory: repository root.
4. Build command: empty (override if needed). Output directory: public.
5. Press Deploy. The generated .vercel.app address is ready to share, subject to deployment protection settings.
6. Optional: Project > Settings > Domains > Add Domain. Enter a domain you own and configure the DNS records shown by Vercel.

No npm install, framework or environment variables are required. The uploaded song starts on the Open invitation button tap, subject to browser media rules.

Before sharing publicly, make sure the couple approves public sharing of their photos and that you have permission to publish the music.
