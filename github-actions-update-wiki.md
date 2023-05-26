# github actions update wiki
### GitHub Actions can be used to update a GitHub wiki automatically. Here's a step-by-step guide on how to set up a GitHub Action to update your wiki:

1. Create a new repository or use an existing one.
2. Create a `.github` folder in the root of your repository if it does not already exist.
3. Inside the `.github` folder, create a new folder called `workflows`.
4. Inside the `workflows` folder, create a new file called `update-wiki.yml`.
5. Open the `update-wiki.yml` file and paste the following content:

```yaml
name: Update Wiki

on:
  push:
    branches:
      - main

jobs:
  update_wiki:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout repository
      uses: actions/checkout@v2

    - name: Set up Python
      uses: actions/setup-python@v2
      with:
        python-version: 3.x

    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install -r requirements.txt

    - name: Generate wiki content
      run: |
        # Replace this with the command to generate your wiki content
        python generate_wiki.py

    - name: Commit and push to wiki
      env:
        WIKI_TOKEN: ${{ secrets.WIKI_TOKEN }}
      run: |
        git config user.name "GitHub Actions"
        git config user.email "actions@github.com"
        git clone https://x-access-token:${WIKI_TOKEN}@github.com/${{ github.repository }}.wiki.git wiki
        cp -r generated_wiki/* wiki/
        cd wiki
        git add .
        git commit -m "Update wiki content (automated)"
        git push
```

6. Replace the `generate_wiki.py` command with the command you use to generate your wiki content.
7. Create a new [Personal Access Token](https://github.com/settings/tokens/new) in your GitHub account with the `repo` scope.
8. Go to your repository's Settings page, then click on "Secrets" in the left sidebar.
9. Click on "New repository secret" and add the Personal Access Token you created earlier as `WIKI_TOKEN`.
10. Commit and push the changes to your repository.

Now, whenever you push to the `main` branch, the GitHub Action will automatically update your wiki.