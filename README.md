# Nexus Manager

![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Plataforma-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![License](https://img.shields.io/badge/Licen%C3%A7a-MIT-green?style=for-the-badge)

Sistema de gestão de inventário e patrimônio para desktop, desenvolvido em Python. Controla equipamentos por meio de etiquetas com QR Code, importa planilhas existentes e exporta relatórios prontos para auditoria. Funciona totalmente offline, com banco de dados SQLite local.

![Tela principal do Nexus Manager](docs/lista.png)

## Funcionalidades

| Funcionalidade | Descrição |
| --- | --- |
| Cadastro completo | Registro de nome, TAG de patrimônio, localização e valor do ativo. |
| QR Code automático | Gera um código QR para cada item, com opção de baixar em PNG para impressão. |
| Relatórios em Excel | Exporta o inventário para uma planilha formatada (tabela azul), pronta para auditoria. |
| Importação de planilhas | Importa dados de arquivos Excel (.xlsx) ou CSV, com mapeamento manual das colunas. |
| Busca | Pesquisa por nome, TAG ou localização. |
| Ordenação | Ordena por mais recentes, nome, TAG, local ou valor (maior e menor). |
| Painel de totais | Mostra a quantidade de itens e o valor total do patrimônio. |
| Paginação | Lista paginada, 30 itens por página. |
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

## Tecnologias

- [Python 3.11](https://www.python.org/): linguagem base.
- [CustomTkinter](https://github.com/TomSchimansky/CustomTkinter): interface gráfica moderna.
- [Pandas](https://pandas.pydata.org/): leitura de Excel e CSV e manipulação de dados.
- [XlsxWriter](https://xlsxwriter.readthedocs.io/): formatação das planilhas exportadas.
- [qrcode](https://pypi.org/project/qrcode/) e [Pillow](https://python-pillow.org/): geração e exibição dos códigos QR.
- [SQLite3](https://www.sqlite.org/index.html): banco de dados leve e embutido.
- [PyInstaller](https://pyinstaller.org/): geração do executável (.exe).

## Instalação (Windows)

Não é necessário ter o Python instalado.

1. Acesse a aba [Releases](https://github.com/joaorizzo0112/Nexus-Manager/releases) deste repositório.
2. Baixe o arquivo `Nexus.exe` da versão mais recente.
3. Coloque o arquivo em uma pasta de sua preferência.
4. Execute o `Nexus.exe`.

Na primeira execução, o sistema cria automaticamente o banco de dados (`inventario.db`) e a pasta de QR Codes (`qrcodes/`) ao lado do executável.

## Executando pelo código-fonte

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

## Importando uma planilha

1. Na aba **Lista**, clique em **Importar** e escolha um arquivo `.xlsx` ou `.csv`.
2. Na janela **Vincular Colunas**, confira se as colunas foram associadas corretamente. Nome e TAG são obrigatórios; Local e Valor são opcionais.
3. Clique em **Confirmar**.

Para testar, use o arquivo [`examples/exemplo_nexus.csv`](examples/exemplo_nexus.csv), com 50 itens de exemplo. Observações sobre o CSV:

- O separador de colunas é a vírgula.
- O valor pode usar ponto como decimal (`1299.90`). Evite separador de milhar.
- Cada TAG deve ser única. Itens com TAG já cadastrada não são importados.

## Dados gerados pelo app

| Item | Descrição |
| --- | --- |
| `inventario.db` | Banco SQLite com todos os equipamentos cadastrados. |
| `qrcodes/` | Imagens PNG dos códigos QR, um arquivo por TAG. |

Esses arquivos ficam ao lado do executável (ou do `Nexus.py`). Para fazer backup, copie o `inventario.db`.

## Estrutura do projeto

```
Nexus-Manager/
├── Nexus.py            # Aplicação principal (interface e lógica)
├── database.py         # Script auxiliar de banco de dados
├── requirements.txt    # Dependências
├── .gitignore          # Arquivos e pastas ignorados pelo Git
├── examples/
│   └── exemplo_nexus.csv   # Planilha de exemplo para importação
├── docs/               # Capturas de tela usadas neste README
│   ├── cadastro.png
│   ├── editar.png
│   ├── importar.png
│   ├── lista.png
│   └── qrcode.png
├── LICENSE
└── README.md
```

## Contribuição

Contribuições são bem-vindas.

1. Faça um fork do projeto.
2. Crie uma branch para sua funcionalidade (`git checkout -b feature/NovaFeature`).
3. Faça o commit (`git commit -m "Adiciona NovaFeature"`).
4. Envie a branch (`git push origin feature/NovaFeature`).
5. Abra um Pull Request.

## Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

Desenvolvido por João Rizzo.
