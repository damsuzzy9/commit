for i in {1..100}; do
  echo "Commit number $i - $(date)" >> progress.md
  git add progress.md
  git commit -m "Progress update $i"

  