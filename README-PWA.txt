BIBLIOTECA CEPK — VERSÃO PWA

O projeto agora inclui:
- manifest.webmanifest com nome, cores e ícones;
- Service Worker (sw.js) para armazenar a estrutura do site em cache;
- botão "Instalar app", exibido quando o navegador oferece a instalação;
- ícones 192x192, 512x512 e maskable.

COMO TESTAR NO VS CODE
1. Extraia o ZIP.
2. Abra a pasta Biblioteca-CEPK-main no VS Code.
3. Instale a extensão "Live Server" (Ritwick Dey).
4. Clique com o botão direito em index.html e escolha "Open with Live Server".
5. No Chrome ou Edge, use o ícone de instalação na barra de endereço ou o botão "Instalar app" do site, quando aparecer.

IMPORTANTE
- PWA exige HTTPS ou localhost. O Live Server usa localhost e serve para testes.
- Para disponibilizar a instalação a outras pessoas, publique o site em uma hospedagem HTTPS
  (por exemplo, Firebase Hosting, GitHub Pages ou outra hospedagem com HTTPS).
- O cache offline mantém a estrutura, estilos, scripts e ícones do site. O catálogo e o painel
  dependem do Firebase/Internet para buscar e atualizar os dados; o uso completo não funciona
  offline.
- O Firebase Authentication e o Firestore continuam dependendo da configuração e das regras
  existentes no projeto.
