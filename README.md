# Nexus Manager

![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Plataforma-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![License](https://img.shields.io/badge/Licen%C3%A7a-MIT-green?style=for-the-badge)

Aplicativo desktop para controle de inventário e patrimônio. Cadastre equipamentos, gere etiquetas com QR Code, importe planilhas que você já tem e exporte relatórios prontos para auditoria. Tudo funciona offline, com banco de dados SQLite local.

![Tela principal do Nexus Manager](docs/lista.png)

## Sumário

- [Funcionalidades](#funcionalidades)
- [Capturas de tela](#capturas-de-tela)
- [Instalação](#instalação)
- [Como usar](#como-usar)
- [Importando uma planilha](#importando-uma-planilha)
- [Dados gerados pelo app](#dados-gerados-pelo-app)
- [Executando pelo código-fonte](#executando-pelo-código-fonte)
- [Tecnologias](#tecnologias)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Próximos passos](#próximos-passos)
- [Contribuição](#contribuição)
- [Licença](#licença)

## Funcionalidades

| Funcionalidade | Descrição |
| --- | --- |
| Cadastro completo | Registro de nome, TAG de patrimônio, localização e valor do ativo. |
| QR Code automático | Gera um código QR para cada item, com opção de baixar em PNG para impressão. |
| Relatórios em Excel | Exporta o inventário para uma planilha formatada (tabela azul), pronta para auditoria. |
| Importação de planilhas | Importa arquivos Excel (.xlsx) ou CSV, com mapeamento manual das colunas. |
| Busca | Pesquisa por nome, TAG ou localização. |
| Ordenação | Ordena por mais recentes, nome, TAG, local ou valor (maior e menor). |
| Painel de totais | Mostra a quantidade de itens e o valor total do patrimônio. |
| Paginação | Lista paginada, com 30 itens por página. |
| Tema claro e escuro | Alterna entre os dois modos pela própria interface. |
| Banco de dados local | SQLite, sem necessidade de internet ou servidor. |

## Capturas de tela

<table>
  <tr>
    <td align="center"><b>Cadastro</b><br><img src="docs/cadastro.png" width="420" alt="Tela de cadastro de item"></td>
    <td align="center"><b>Importação</b><br><img src="docs/importar.png" width="300" alt="Janela de mapeamento de colunas"></td>
  </tr>
  <tr>
    <td align="center"><b>Edição</b><br><img src="docs/editar.png" width="260" alt="Janela de edição de item"></td>
    <td align="center"><b>QR Code</b><br><img src="docs/qrcode.png" width="240" alt="QR Code gerado para um item"></td>
  </tr>
</table>

## Instalação

Para usar o aplicativo no Windows, não é necessário ter o Python instalado.

1. Acesse a aba [Releases](https://github.com/joaorizzo0112/Nexus-Manager/releases) deste repositório.
2. Baixe o arquivo `Nexus.exe` da versão mais recente.
3. Coloque o arquivo em uma pasta de sua preferência.
4. Execute o `Nexus.exe`.

Na primeira execução, o sistema cria automaticamente o banco de dados (`inventario.db`) e a pasta de QR Codes (`qrcodes/`) ao lado do executável.

> O executável não é assinado digitalmente, então o Windows (SmartScreen) ou o antivírus pode exibir um aviso na primeira execução. Se preferir, rode pelo [código-fonte](#executando-pelo-código-fonte).

## Como usar

1. **Cadastre os itens.** Na aba **Cadastro**, informe nome e TAG (obrigatórios), local e valor, e clique em **Registrar**. Para cadastrar vários de uma vez, use a [importação de planilhas](#importando-uma-planilha).
2. **Consulte o inventário.** Na aba **Lista**, use a busca e a ordenação. O painel no topo mostra o total de itens e o valor do patrimônio.
3. **Gere as etiquetas.** Clique em **QR** no item desejado e use **Baixar PNG** para salvar a imagem e imprimir.
4. **Corrija ou remova.** Use o botão de lápis para editar um item e o botão vermelho para excluí-lo.
5. **Gere o relatório.** Clique em **Excel** para exportar o inventário em uma planilha formatada.

## Importando uma planilha

1. Na aba **Lista**, clique em **Importar** e escolha um arquivo `.xlsx` ou `.csv`.
2. Na janela **Vincular Colunas**, confira se as colunas foram associadas corretamente. Nome e TAG são obrigatórios; Local e Valor são opcionais.
3. Clique em **Confirmar**.

Para testar, use o arquivo [`examples/exemplo_nexus.csv`](examples/exemplo_nexus.csv), com 50 itens de exemplo. Observações sobre o CSV:

- O separador de colunas é a vírgula.
- O valor pode usar ponto como decimal (`1299.90`). Evite separador de milhar.
- Cada TAG deve ser única. Itens com uma TAG já cadastrada não são importados.

## Dados gerados pelo app

| Item | Descrição |
| --- | --- |
| `inventario.db` | Banco SQLite com todos os equipamentos cadastrados. |
| `qrcodes/` | Imagens PNG dos códigos QR, um arquivo por TAG. |

Esses arquivos ficam ao lado do executável (ou do `Nexus.py`). Para fazer backup, copie o `inventario.db`.

## Executando pelo código-fonte

Requer Python 3.11 e Windows.

1. Clone o repositório:

   ```bash
   git clone https://github.com/joaorizzo0112/Nexus-Manager.git
   cd Nexus-Manager
   ```

2. Crie e ative um ambiente virtual (recomendado):

   ```bash
   python -m venv venv
   .\venv\Scripts\activate
   ```

3. Instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

4. Execute o sistema:

   ```bash
   python Nexus.py
   ```

## Tecnologias

- [Python 3.11](https://www.python.org/): linguagem base.
- [CustomTkinter](https://github.com/TomSchimansky/CustomTkinter): interface gráfica moderna.
- [Pandas](https://pandas.pydata.org/): leitura de Excel e CSV e manipulação de dados.
- [XlsxWriter](https://xlsxwriter.readthedocs.io/): formatação das planilhas exportadas.
- [qrcode](https://pypi.org/project/qrcode/) e [Pillow](https://python-pillow.org/): geração e exibição dos códigos QR.
- [SQLite3](https://www.sqlite.org/index.html): banco de dados leve e embutido.
- [PyInstaller](https://pyinstaller.org/): geração do executável (.exe).

## Estrutura do projeto

```
Nexus-Manager/
├── Nexus.py                # Aplicação principal (interface e lógica)
├── requirements.txt        # Dependências
├── .gitignore              # Arquivos e pastas ignorados pelo Git
├── examples/
│   └── exemplo_nexus.csv   # Planilha de exemplo para importação
├── docs/                   # Capturas de tela usadas neste README
├── LICENSE
└── README.md
```

## Próximos passos

Ideias para as próximas versões:

- Leitura de QR Code pela webcam, com histórico de movimentação dos itens.
- Impressão de folhas de etiquetas em PDF, com vários QR Codes por página.
- Backup e restauração do banco de dados pela própria interface.
- Campos adicionais, como status e responsável pelo item.
- Testes automatizados e geração do executável via GitHub Actions.

## Contribuição

Contribuições são bem-vindas.

1. Faça um fork do projeto.
2. Crie uma branch para sua funcionalidade (`git checkout -b feature/NovaFeature`).
3. Faça o commit (`git commit -m "feat: adiciona NovaFeature"`).
4. Envie a branch (`git push origin feature/NovaFeature`).
5. Abra um Pull Request.

Os commits seguem o formato `tipo: resumo`, com tipos como `feat`, `fix`, `docs`, `refactor` e `chore`.

## Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

Desenvolvido por [João Rizzo](https://github.com/joaorizzo0112).
