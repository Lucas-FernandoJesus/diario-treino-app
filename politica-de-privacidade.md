# Política de Privacidade do Diário de Treino

**Versão 1.9, de 10 de dezembro de 2026**

Esta política explica quais dados o aplicativo Diário de Treino ("app") usa, onde eles ficam e quais são os seus direitos, de acordo com a Lei Geral de Proteção de Dados (Lei 13.709/2018, LGPD).

## Resumo

- **Tudo o que você registra fica salvo só no seu celular.** O app não tem conta, login nem servidor, e o desenvolvedor não recebe nem tem acesso aos seus dados.
- Só sai do celular o que **você** decide compartilhar: o seu placar no ranking ou um arquivo de backup que você exporta.
- Você pode ver, corrigir, exportar e apagar seus dados a qualquer momento, no próprio app.

## 1. Quais dados o app guarda

No seu aparelho ficam:
- **Cadastro:** nome ou apelido, sexo, idade, altura, peso, objetivo e se já treina. O app não pergunta sobre lesões ou doenças.
- **Treinos:** exercícios, cargas, repetições, séries feitas, observações e, nos treinos registrados em versões antigas, dor ou incômodo (0 a 10).
- **Corpo:** peso, cintura, braço, coxa e água consumida.
- **Foto de perfil (opcional):** a imagem que você escolher, reduzida, guardada só no aparelho. Ela não vai para o ranking nem para outras pessoas.
- **Locais de treino (opcional):** o nome e as coordenadas (latitude e longitude) dos locais que você adicionar, o número de visitas a cada um e a data da última visita, e a posição aproximada (cerca de 100 metros) dos lugares em que você pediu para o app não perguntar de novo, que você pode apagar no Perfil.
- **Ranking:** academia e cidade (opcionais), e os placares de amigos que você adicionou.
- **Preferências:** aceite destes termos, rascunho do treino do dia e estado do timer.

Peso, medidas e dor são **dados pessoais sensíveis referentes à saúde** (art. 5º, II, da LGPD). O app só os usa para mostrar seus registros, gráficos, metas e avisos.

## 2. Base legal

O uso desses dados se baseia no seu **consentimento específico** (art. 7º, I, e art. 11, I, da LGPD), que você dá ao aceitar esta política no cadastro. Você pode retirar o consentimento a qualquer momento apagando os dados do app ou desinstalando-o.

## 3. Onde os dados ficam

Os dados ficam no armazenamento interno do app, no seu celular. Na versão web, que abre dentro do Claude, eles ficam no espaço de dados da sua conta, visível só para você.

Se o backup automático do Android estiver ligado no seu celular, o próprio sistema pode guardar uma cópia criptografada dos dados do app na sua conta Google, para restaurar ao trocar de aparelho. Essa cópia é gerenciada pelo Google, e o desenvolvedor não tem acesso a ela. Você pode desligar isso nas configurações de backup do Android.

## 4. Quando algum dado sai do celular

Só nestes casos, sempre por ação sua:
- **Troca de placar no ranking:** vão para o amigo o seu nome, academia, cidade, pontos do mês e totais, número de treinos no mês e a data do placar. **Nenhum dado de saúde** (peso, medidas, dor, cargas) é enviado. A troca acontece por Bluetooth ou Wi-Fi direto entre os celulares, usando o serviço Nearby Connections do Google Play Services, ou pelo app de mensagens que você escolher (WhatsApp, Quick Share etc.).
- **Atualização automática do ranking:** só se você ligar a opção "Atualizar sozinho quando um amigo estiver por perto" no Ranking (ela vem desligada). Com ela ligada, enquanto o app está aberto na tela ele procura por Bluetooth os amigos que você já adicionou e troca o placar com eles sem você tocar em nada. Para se reconhecerem, os celulares anunciam só uma etiqueta que muda todo dia, calculada a partir do código do seu perfil no app, **sem o seu nome**; quem não trocou o placar diretamente com você não consegue saber de quem ela é. Na troca manual por Bluetooth, que dura até 90 segundos depois que você toca no botão, o seu nome aparece para os celulares por perto, para o amigo achar o seu. A troca só acontece quando os dois já se adicionaram, e envolve os mesmos dados da troca manual. Quando o app sai da tela, a procura para.
- **Placares repassados:** junto com o seu placar vão os placares dos amigos que **você** adicionou (nome, academia, cidade, pontos e número de treinos, com um código protegido no lugar do código do perfil deles), até 25, para que eles apareçam em "Adições gerais" no ranking de quem recebe. Só vão os amigos que deixaram ligada a opção "Deixar meus amigos mostrarem meu placar para os amigos deles", e só um nível: quem recebe não repassa esses placares adiante. Você pode desligar essa opção no Ranking a qualquer momento; a partir da próxima troca, seu placar deixa de ser repassado. Quem recebeu um placar repassado pode removê-lo do ranking, e ele não volta por repasse.
- **Backup e planilhas (CSV):** o app salva o arquivo na pasta Download/DiarioTreino ou envia para o app que você escolher. Esses arquivos contêm **todos** os seus dados, inclusive os de saúde. Guarde-os com cuidado e só envie para quem você confia. Além disso, uma vez por semana o app guarda sozinho um backup em Download/DiarioTreino, só no próprio celular, e mantém os 4 mais recentes; ele não é enviado para lugar nenhum. Esses arquivos ficam na pasta Download mesmo depois de desinstalar o app. Ao abrir um arquivo de backup no app, ele mostra o que tem no arquivo e só restaura se você confirmar.

## 5. Conexões com a internet

O app funciona sem internet. Quando há conexão, ele acessa:
- **GitHub** (api.github.com e github.com), para conferir se há versão nova e baixar a atualização;
- **Google Fonts**, para as fontes do texto;
- **YouTube** (youtube-nocookie.com), só quando você abre um vídeo de exercício;
- **Formulário de feedback (Google Forms)**, só quando você toca em "Relatar um problema", "Dar uma sugestão" ou "Vídeo errado? Avise". O app abre o formulário no navegador já preenchido com o tipo de relato, a versão do app, o modelo do celular e a versão do Android e, se for o caso, o exercício e o link do vídeo. Nada é enviado até você tocar em Enviar no formulário, e você pode apagar ou mudar qualquer campo antes. As respostas ficam numa planilha do desenvolvedor, no Google, e servem só para corrigir erros e melhorar o app. Não escreva dados de saúde ou de contato na mensagem se não quiser.
- **OpenStreetMap** (overpass-api.de e nominatim.openstreetmap.org), só quando você toca em "Procurar academias perto" ou busca um local pelo nome. Nesse momento o app envia a sua localização aproximada (arredondada para cerca de 100 metros) ou o nome que você digitou, para receber a lista de academias. O app pede a sua confirmação na primeira vez.

Esses serviços recebem dados técnicos normais de qualquer acesso à internet, como endereço IP e modelo do aparelho, e seguem as próprias políticas de privacidade. Fora a busca de academias descrita acima, o app não envia a eles nenhum dado do seu cadastro, dos seus treinos ou da sua localização.

## 6. Permissões do celular

- **Notificações e alarmes:** para o timer de descanso avisar o fim do intervalo, mesmo com a tela apagada, e para os lembretes de treino e de água que você ligar em Perfil. Os lembretes são agendados no próprio celular, mesmo com o app fechado; a permissão de iniciar junto com o celular serve só para reagendá-los depois de reiniciar.
- **Dispositivos por perto, Bluetooth, Wi-Fi e localização:** para a troca de placar com quem está perto. O serviço de troca do Android (Nearby Connections) exige a permissão de localização para procurar aparelhos por perto; nessa função o app não lê nem guarda a sua localização. Elas servem tanto para a troca manual quanto para a atualização automática do ranking. Se você negar essas permissões, a troca por Bluetooth não funciona, mas a troca por mensagem continua disponível.
- **Localização para os locais de treino (opcional):** só se você adicionar um local ou ligar "Avisar quando eu estiver em um local novo". O app lê a localização do celular ao abrir, compara com os seus locais **dentro do próprio aparelho** e, se você estiver num lugar novo, pergunta se quer adicioná-lo. Se você estiver em um dos seus locais, o app soma uma visita a ele (no máximo uma a cada 4 horas). Ele não guarda um histórico de onde você esteve, só o total de visitas e a data da última, e não envia sua localização para ninguém, nem para o desenvolvedor, a não ser na busca de academias pelo OpenStreetMap, quando você pede. Você pode desligar o aviso no app ou negar a permissão no Android.
- **Fotos e arquivos:** para escolher a foto de perfil e restaurar um backup, só quando você toca na opção.
- **Arquivos (Download):** para salvar backups e planilhas quando você pede e o backup semanal automático.

Você pode negar ou retirar essas permissões nas configurações do Android. Só a função ligada a cada uma deixa de funcionar.

## 7. Por quanto tempo os dados ficam

Enquanto você mantiver o app instalado e não apagar os dados. Para apagar tudo, desinstale o app ou use "Limpar armazenamento" nas configurações do Android. Registros individuais podem ser excluídos dentro do app. Os backups e planilhas na pasta Download/DiarioTreino (os que você salvou e os automáticos) e os que você enviou para outros apps **não** são apagados ao desinstalar: apague a pasta pelo app Arquivos.

## 8. Seus direitos

Pela LGPD (art. 18), você tem direito a confirmar, acessar, corrigir, exportar e apagar seus dados, e a retirar o consentimento. Como os dados ficam só com você, tudo isso é feito diretamente no app:
- **acessar e corrigir:** nas abas do app e em Plano → Seus dados;
- **exportar:** em Corpo → Backup e troca de celular (backup e CSV);
- **apagar:** excluindo registros, ou desinstalando o app.

## 9. Crianças e adolescentes

O app é destinado somente a maiores de 18 anos, e o cadastro não aceita idade menor. O app não coleta de propósito dados de crianças e adolescentes.

## 10. Segurança

Os dados ficam protegidos pelo próprio sistema do celular, que impede outros apps de lê-los. Os vídeos do YouTube abertos dentro do app não têm acesso aos seus dados, e outros apps não conseguem disparar notificações em nome do Diário de Treino. Recomendamos manter o bloqueio de tela ativado e o Android atualizado.

## 11. Mudanças nesta política

Esta política pode ser atualizada junto com o app. Cada versão tem número e data. Quando houver mudança, o app mostra o que mudou no Perfil. Se a mudança afetar o uso dos seus dados de forma importante, o app pede um novo aceite; recursos novos e opcionais pedem a sua confirmação na hora de usar.

## 12. Contato

Dúvidas sobre privacidade podem ser enviadas pela página pública do app no GitHub, na aba Issues: https://github.com/Lucas-FernandoJesus/diario-treino-app/issues
