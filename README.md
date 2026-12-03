# CAD_Practical_2037
This is the practical for exam

mkdir -p .github/workflows
nano .github/workflows/ci.yml
--- Content ---
name: DevOps CI
on:
  push:
    branches: [ main, development ]
  pull_request:
    branches: [ main, development ]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4
      - name: Check Git Version
        run: git --version
      - name: Run Test
        run: |
          echo "Running CI Tests..."
          test -f index.html
          echo "All tests passed!"
--- End of file ---
git add .github/workflows/ci.yml
git commit -m "Add GitHub Actions CI"
git push
