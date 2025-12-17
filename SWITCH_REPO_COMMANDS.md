# Commands to Switch Repository

## ⚠️ Replace YOUR_NEW_REPO_URL with your actual new repository URL

```bash
# Step 1: Remove the old remote
git remote remove origin

# Step 2: Add your new repository
git remote add origin YOUR_NEW_REPO_URL

# Step 3: Verify the remote
git remote -v

# Step 4: Check what will be committed (verify .env is NOT listed)
git status

# Step 5: Stage all changes
git add .

# Step 6: Verify .env is NOT in staging (should not appear)
git status

# Step 7: Commit your changes
git commit -m "Initial commit: Migrate to new Supabase backend"

# Step 8: Push to new repository
git push -u origin main
```

**If your new repository uses `master` instead of `main`:**

```bash
git push -u origin main:master
```
