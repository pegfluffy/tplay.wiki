# Installing
## Building
primeiro, instale o git e o python.
```terminal
pkg install git python
```
depois, clone o repositório:
```terminal
git clone https://www.github.com/pegfluffy/tplay
```

acesse a pasta `tplay` (ou a pasta que você criou),copie algumas pastas para uma nova pasta (recomendado:`build-tplay`), depois construa:
```terminal
cd tplay
mkdir build-tplay
cp DEBIAN data build-tplay
dpkg-deb --build build-tplay tplay.deb
```
depois que construir, instale o arquivo:
```terminal
pkg install ./tplay.deb
```
espere...
e aproveite!
## Regras e dicas
### Regras (construção)
1. não entre em `build-tplay`.
2. não saia da pasta que tem o resultado do git clone.
### Dicas
- qualquer problema no `tplay` você pode falar no issues. 