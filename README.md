# Processador de arquivos

CLI em Node.js que processa arquivos em lote: estatísticas, hash e organização por extensão — usando os módulos centrais `fs`, `path` e `crypto`.

> **Status:** 🚧 em construção — este README descreve o projeto planejado. As seções marcadas com *(a implementar)* ainda não existem no código.

---

## 📋 Sobre

Este projeto resolve um problema comum: quando você tem uma pasta cheia de arquivos misturados, entender o que tem lá e organizar tudo dá trabalho manual.

A ferramenta recebe um diretório (ou um arquivo) e oferece três operações:

- **Estatísticas** — quantos arquivos, tamanho total, distribuição por extensão e os maiores arquivos
- **Hash** — calcula o hash criptográfico de cada arquivo, para verificação de integridade
- **Organização** — move os arquivos para subpastas por extensão (ou por data)

Projeto do **bloco 2 — Node.js Módulos Principais** da minha trilha de Desenvolvimento Back-End e APIs. O objetivo é exercitar na prática leitura e escrita de arquivos, manipulação de caminhos, streams e hashing.

---

## 🛠️ Tecnologias

| Camada | Tecnologia |
|---|---|
| Runtime | Node.js (CommonJS) |
| Arquivos | módulo `fs` (`readdir`, `stat`, `createReadStream`) |
| Caminhos | módulo `path` (`join`, `extname`, `basename`, `resolve`) |
| Hash | módulo `crypto` (`createHash('sha256')`) |
| Entrada de dados | módulo `process` (`argv`) |
| Desenvolvimento | nodemon |

**Zero dependências em runtime** — só os módulos que já vêm com o Node.

---

## 🚀 Como rodar

```bash
# Clone o repositório
git clone https://github.com/Gabriel-Soares-code/processador-de-arquivos.git
cd processador-de-arquivos

# Não há dependências de runtime, mas instale o nodemon para desenvolvimento
npm install
```

### Uso *(a implementar)*

```bash
# Estatísticas de uma pasta
node src/index.js stats ./minha-pasta

# Hash de um arquivo
node src/index.js hash ./minha-pasta/arquivo.pdf

# Organizar por extensão
node src/index.js organize ./minha-pasta
```

---

## 📁 Estrutura do projeto

```
processador-de-arquivos/
├── src/
│   ├── index.js          # entrada da CLI: lê os argumentos e chama o comando
│   ├── commands/
│   │   ├── stats.js      # estatísticas de um diretório
│   │   ├── hash.js       # hash de arquivos
│   │   └── organize.js   # organização por extensão
│   └── utils/
│       ├── walk.js       # percorre diretórios recursivamente
│       └── format.js     # formatação de tamanho e data para exibição
├── test.js               # testes com o módulo assert do Node
├── package.json
├── LICENSE
└── README.md
```

---

## 🧠 O que preciso implementar

- [ ] Ler e validar os argumentos da linha de comando (`process.argv`)
- [ ] Percorrer um diretório recursivamente (`fs.readdir` com `withFileTypes`)
- [ ] Coletar estatísticas de cada arquivo (`fs.stat`)
- [ ] Agrupar por extensão (`path.extname`)
- [ ] Formatar tamanhos legíveis (B, KB, MB, GB)
- [ ] Calcular hash com `crypto.createHash`
- [ ] Usar streams para ler arquivos grandes sem carregar tudo na memória
- [ ] Mover arquivos para subpastas por extensão (`fs.rename`)
- [ ] Tratar erros: pasta inexistente, permissão negada, arquivo em uso
- [ ] Escrever testes com o módulo `assert`

---

## 📌 Decisões de projeto

*(preencher conforme o projeto avança — esta seção vale mais que o código para quem lê o repo)*

- Por que streams em vez de `readFileSync` para o hash?
- O que acontece se dois arquivos tiverem o mesmo nome na organização?
- Como evitar mover arquivos para dentro da própria pasta de destino?

---

## 📄 Licença

MIT

---

## Autor

Gabriel Soares Parrião
🔗 [GitHub](https://github.com/Gabriel-Soares-code) · 💼 [LinkedIn](https://linkedin.com/in/gabriel-s-)

