### Clonar o repositório do Projeto Ravin

```
git clone https://github.com/regis-amaral/ProjetoRavin.git
```

### Criar novo ramo de trabalho a partir da master (main)

A partir da página do projeto Ravin: [https://github.com/users/regis-amaral/projects/5](https://github.com/users/regis-amaral/projects/5)

Gere uma nova issue a partir da UC que será desenvolvida, verifique o número da issue que foi gerada.

Na sequência, utilize a linha de comando dentro da pasta raiz do projeto para criar uma nova branch de trabalho a partir da master (main):

git checkout -b issue-{nº da Issue}_uc-{nº da UC} main

exemplo:
```
git checkout -b issue-13_uc-04 main
```