- name: Setup Node.js via nodenv
  run: |
    eval "$(nodenv init -)"
    nodenv install -s
    node -v