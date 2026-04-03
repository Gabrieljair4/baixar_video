# baixar_video
Este script Python automatiza o download de vídeos do YouTube diretamente no ambiente Google Colab, utilizando a biblioteca yt-dlp (fork moderno e mais eficiente do youtube-dl). O usuário fornece apenas o link do vídeo, e o script gerencia todo o processo de extração, download e salvamento.
# YouTube Downloader para Google Colab
# Execute este código em uma célula do Colab

# 1. Instalar a biblioteca necessária
!pip install yt-dlp -q

# 2. Importar módulos
import os
from yt_dlp import YoutubeDL

# 3. Função para baixar vídeo (apenas com o link)
def baixar_video_youtube(url, pasta_destino="/content/downloads", qualidade="best"):
    """
    Baixa um vídeo do YouTube a partir do link fornecido.
    
    Parâmetros:
    - url: link do YouTube
    - pasta_destino: local onde salvar o arquivo (padrão: /content/downloads)
    - qualidade: "best" (melhor qualidade), "worst" (pior), "720p", "480p", etc.
    """
    
    # Criar a pasta de destino se não existir
    os.makedirs(pasta_destino, exist_ok=True)
    
    # Configurações do downloader
    ydl_opts = {
        'outtmpl': f'{pasta_destino}/%(title)s.%(ext)s',  # nome do arquivo
        'format': qualidade,  # qualidade do vídeo
        'quiet': False,       # mostrar logs
        'no_warnings': False,
        'ignoreerrors': True,
        'extract_flat': False,
    }
    
    try:
        with YoutubeDL(ydl_opts) as ydl:
            print(f"Iniciando download do vídeo: {url}")
            info = ydl.extract_info(url, download=True)
            nome_arquivo = ydl.prepare_filename(info)
            print(f"\n✅ Download concluído!")
            print(f"📁 Salvo em: {nome_arquivo}")
            return nome_arquivo
    except Exception as e:
        print(f"❌ Erro ao baixar: {e}")
        return None

# 4. Exemplo de uso (substitua pelo link desejado)
if __name__ == "__main__":
    # Insira o link do YouTube aqui
    link = input("Cole o link do YouTube: ").strip()
    
    if link:
        baixar_video_youtube(link)
    else:
        print("Nenhum link fornecido.")
