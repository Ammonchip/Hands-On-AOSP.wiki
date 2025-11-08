**1 - Encontre o código fonte que define o comportamento desse grid 3x3**

caminho: frameworks/base/core/java/com/android/internal/widget/LockPatternView.java

_Linha 192_

**2 - Encontre a linha que compara se o desenho inserido na tela é o padrão certo.**

caminho: frameworks/base/core/java/com/android/internal/widget/LockPatternUtils.java

_Linha 591_

**Resolução do desafio:**

Para resolver o desafio utilizei o Android Code Search para localizar onde o sistema Android define o comportamento do grid 3x3 do padrão de desbloqueio e onde ocorre a comparação o padrão desenhado como o padrão salvo. 

Identifiquei dois arquivos principais: 

**LockPatternView.java (linha 192)** - responsável pelo desenho e detecção do padrão 3x3.

**LockPatternUtils.java (linha 591)** - realiza a verificação do padrão inserido, comparando comom o salvo o sistema.

Esses dois arquivos juntos controlam a lógica visual e funcional do desbloqueio por padrão no Android.

**Relatório:**

O desafio foi desenvolvido por **Roger Mateus França da Silva**. Realizou a busca no Android Code Search para localizar os arquivos responsáveis pelo comportamento do grid 3x3 e pela validação do padrão de desbloqueio. Analizando os arquivos LockPatternView.java (linha 192) e LockPatternUtils.java (linha 591) e registrando as descobertas no relatório da task.
