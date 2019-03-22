Je ne sais pas quoi mettre.

## Principaux accès admin
  - [Heroku](https://demo-e-controle.herokuapp.com/admin)
  - [Dev](https://e-controle-dev-beta.ccomptes.fr/admin)
  - [PPROD](https://e-controle-dev-beta.ccomptes.fr/admin/)
  - [PROD](https://e-controle-beta.ccomptes.fr/admin)

## Mots de passe
Disponible dans le gestionnaire de mots de passe (en cours de réalisation)

## [Optionnel] Commandes git qui peuvent servir
Alias pour des commandes qu'on utilise souvent, à mettre dans ton `~/.gitconfig`, si toi aussi tu n'arrives jamais à te rappeler des commandes de git.

Exemple : `git unstage` fait la même chose que `git reset HEAD`.

```
[alias]
        datetree = log --graph --pretty=format:\"%C(auto) %h %C(blue)%aN %C(magenta)%ad%C(reset) %C(auto)%d %s\" --all --date=short
        tree = log --graph --pretty=format:\"%C(auto) %h %C(blue)%aN%C(reset) %C(auto)%d %s\" --all --date=short
        unstage = reset HEAD
        uncommitlastcommit = reset HEAD~1
        forgetlastcommit = reset --hard HEAD~1
        editbranch = "!f() { git rebase -i HEAD~$1; }; f"
        stashunstaged = stash save --keep-index
```