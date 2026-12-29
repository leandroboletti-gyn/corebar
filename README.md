# CoreBar

Barra flutuante para Windows que reúne as informações do PC no topo da tela, sem atrapalhar o uso. Ela se recolhe quando não está em uso e os cliques passam por ela, exceto nos botões.

## O que faz
- Uso e temperatura da CPU e da placa de vídeo
- Uso de RAM e de VRAM
- Velocidade de download e upload e espaço livre no disco C:
- Hora, data, cidade, temperatura e chance de chuva
- Música do Deezer e do Spotify, com capa e controles
- Modo jogo compacto, com FPS
- Cores, tamanho, opacidade e posição personalizáveis
- Liberação de RAM e limpeza de arquivos temporários
- Início junto com o Windows e atualização com autorização do usuário
- Um sistema de Crosshair que voce vai adorar

## Como foi feito
Desenvolvido em C# com .NET 10. Usa a biblioteca LibreHardwareMonitor para os sensores, o PresentMon para o FPS, o Open-Meteo para o clima e o QRCoder para o QR Code de apoio.

## Requisitos
Windows 10 ou 11 (64 bits). O programa pede permissão de administrador. Se a temperatura da CPU não aparecer, instale o driver PawnIO (pawnio.eu).

## Instalação
Baixe o Instalador_CoreBar.zip, extraia e execute o instalar.bat.

O programa não possui assinatura digital, então o Windows pode exibir um aviso de editor desconhecido.

Versão: 0.01
Criado por Leandro Boletti Alves
© 2026 CoreBar. Todos os direitos reservados.
