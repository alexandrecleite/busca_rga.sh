# Busca Avançada de Textos   

Script para se fazer buscas de textos em variados formatos através do gerenciador de arquivos ou linha de comando.
Utiliza o Zenity para mostrar as janelas do script e a base principal é o ripgrep-all (rga), mas contém outras dependências também (instalação abaixo).   

O script pode buscar texto nos seguintes formatos de arquivo:   
**ods, odp, xlsx, xls, ppt, pptx, rar, cdr, tdraw, ai** (tratados direto pelo script), mais **pdf, docx, odt, epub, fb2, ipynb, html/htm, zip/jar, tar, gz, bz2, xz, zst, tgz, sqlite/db**, legendas em **mkv/mp4/avi/webm** e qualquer arquivo de texto puro (**txt, md, csv, sh, log, xml** etc.) pelo rga.   

Os formatos do rga (ripgrep-all) dependem da versão instalada, então vale conferir com rga --rga-list-adapters.   

Ao abrir o script, ele pergunta o tipo de busca, se normal ou invertida. Essa invertida é o mesmo que utilizar o grep com a opção -v   
que utilizo, por exemplo, para ver arquivos de scripts sem os comentários. (no caso, utilizo a string **^#** para buscar linhas iniciadas com #)   

O script também funciona com regex (expressões regulares) e ignora acentuações. Então pode-se buscar palavras que sejam acentuadas mesmo digitando o termo sem acentos.   
Para utilizar direto na linha de comando precisa-se passar o caminho de alguma pasta ou nome de arquivo(s). Se estiver como uma ação no gerenciador de arquivos, depende de como será o comando dessa ação. No Thunar, precisa se usar o **%F** ($HOME/Scripts/busca_rga.sh %F), já no Nautilus, é só colocar na pasta de scripts dele. No Nemo também utiliza o **%F** na linha **Exec=**   

O script mostra os arquivos que contém o termo de busca e também mostra o número da linha em que encontrou o termo.   

<p align="center"> 
<img width="482" height="322" alt="janela1" src="https://github.com/user-attachments/assets/014e6709-b7ea-4b81-ba4e-2dfc950a9cf0" /><BR><BR>
<img width="302" height="251" alt="janela2" src="https://github.com/user-attachments/assets/7d2528a9-25cd-41fc-96c6-b3cbe1ff3cab" /><BR><BR>
<img width="937" height="545" alt="selecao_arqs" src="https://github.com/user-attachments/assets/975436bb-3963-4f46-9097-7ad75dc759aa" /><BR><BR>
<img width="937" height="545" alt="menu_script" src="https://github.com/user-attachments/assets/06369dd9-bc02-446d-bcb4-2b2c4f0481c0" /><BR><BR>
<img width="802" height="602" alt="janela3" src="https://github.com/user-attachments/assets/1b0bcf26-d8b8-4d01-8b1e-ab412123525d" /><BR>
</p>

## Instalação

**Debian (Sid):**   
  `sudo apt install zenity jq unzip poppler-utils odt2txt xlsx2csv catdoc unrar libcdr-tools ripgrep ripgrep-all pandoc ffmpeg`   

  Obs.: o "unrar" fica no componente non-free do Debian; habilite-o no
  sources.list se a instalação falhar.   

**Linux Mint / Ubuntu:**   
  `sudo apt install zenity jq unzip poppler-utils odt2txt xlsx2csv catdoc unrar libcdr-tools ripgrep pandoc ffmpeg`    
       
  O pacote "ripgrep-all" não existe no apt do Mint/Ubuntu: baixe o binário
  em https://github.com/phiresky/ripgrep-all/releases e copie "rga" e
  "rga-preproc" para /usr/local/bin.

**Fedora:**   
  `sudo dnf install zenity jq unzip poppler-utils odt2txt catdoc libcdr-tools ripgrep pandoc ffmpeg-free`   
       
  - xlsx2csv: pipx install xlsx2csv   
  - unrar: repositório RPM Fusion (non-free)   
  - rga: binário do GitHub (mesmo link acima) ou "cargo install ripgrep_all"
   
  (nomes de pacotes do Fedora: confira com "dnf search" se algum falhar)      

