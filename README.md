# My Basic Style for React

This template provides a minimal setup to get my React writing Style

## run this bash command

npm install -D @types/node prettier husky lint-staged

## then do this steps :

- prune css and the jsx/tsx's
- copy paste all this files to the repo directory

## instal this extention in VSCode

- Eslint {Microsoft}
- Prettier - Code Formatter {Prettier}
- Error Lens {Alexander}
- Auto Rename tag {Jun Han}
- Gitlens - Git Supercharged {GitKraken}

## whats in here :

.vscode/settings.json (setup vscode biasa - formatonsave, eslint)
.gitignore (gitignore biasa )
vite.config.js ( alias )

.prettierrc.json ( pretierr biasa )
.prettierignore ( pretierrignore biasa )

eslint.config.js ( tambah rules )

./husky/pre-commit ( 'npx lint-staged' )
package.json ( tambah prepare di script + lint-staged)
