# Basike: Post Photo — Como gerar o APK pelo celular (sem PC)

1. Crie uma conta gratuita em **github.com** pelo navegador do celular.
2. Toque em **New repository** (Novo repositório), dê o nome `basike-post-photo` e toque em **Create repository**.
3. Extraia este arquivo `.zip` no seu celular e envie todos os arquivos para o repositório (incluindo a pasta `.github/workflows/build-apk.yml`).
   - Dica: se usar o app **GitHub** ou o site no modo computador, basta manter exatamente a estrutura de pastas.
4. No GitHub, abra a aba **Actions**. O workflow **Gerar APK Basike Post Photo** vai rodar automaticamente (leva cerca de 3 a 5 minutos).
5. Quando aparecer o ícone verde de concluído, toque na execução, role até **Artifacts** e baixe **`Basike-Post-Photo-APK`**.
6. Extraia o `app-debug.apk` e instale no seu Galaxy S20!

## O que o APK nativo faz
- Abre o **gerenciador de arquivos nativo** com o botão **"Usar esta pasta"** (`ACTION_OPEN_DOCUMENT_TREE`) e salva a permissão permanentemente.
- Galeria dedicada **apenas** às fotos da pasta escolhida (ex.: `Camerinha` ou `DCIM/CAM929`).
- Visual **Liquid Glass / Frosted Glass** com Material 3 Expressive.
- **Barra inferior de botão único** que se expande suavemente para o lado revelando Galeria, Transferir, Editor, Pasta e IA 2000.
- Motor **IA Anos 2000** com análise real da foto, presets (*CCD 2004*, *Flash Y2K*, *Praia 2006*, *Noite Urbana*, *P&B Digital*), brilho suave CCD, grão orgânico e exportação JPEG na galeria (`Pictures/BasikePostPhoto`).
