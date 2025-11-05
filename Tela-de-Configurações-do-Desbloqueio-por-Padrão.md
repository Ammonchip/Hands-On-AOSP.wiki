# 2 Encontre o código fonte que controla a tela de configurações do desbloqueio por padrão

### 2.0.1 Método que escolhe qual Activity será a próxima de acordo com a opção selecionada

Esse papel é do método:

return setUnlockMethod(key);

Função dele:
Ele analisa qual item de menu (pattern, PIN, password, etc.) o usuário clicou e, conforme a key, escolhe qual activity iniciar em seguida (por exemplo ChooseLockPattern.class se for padrão, ou ChooseLockPassword.class se for senha).

### 2.0.2 encontrar o método que é responsável efetivamente inicia a próxima activity.
O método updateUnlockMethodAndFinish(int quality, boolean disabled, boolean chooseLockSkipped) é o responsável direto por iniciar a próxima Activity.
Ele valida se o usuário confirmou a senha anterior, determina o tipo de bloqueio selecionado e cria o Intent correto usando getIntentForUnlockMethod().
Por fim, executa o comando startActivityForResult(intent, ...), que efetivamente abre a tela de configuração correspondente (como ChooseLockPattern.java para o padrão ou ChooseLockPassword.java para o PIN/senha)

### 2.0.3 Mostre um print e uma breve descrição da classe que controla a tela de configurações do método de desbloqueio padrão

<img width="950" height="419" alt="Screenshot_20251104_204330" src="https://github.com/user-attachments/assets/927e6170-c2b6-4cfd-8b63-c4f007ae1d5e" />

A classe ChooseLockPattern, localizada em packages/apps/Settings/src/com/android/settings/password/ChooseLockPattern.java, controla a tela de configuração do método de desbloqueio por padrão.
É ela quem exibe a interface para desenhar e confirmar o padrão de bloqueio, sendo iniciada a partir do método updateUnlockMethodAndFinish() na ChooseLockGenericFragment.

alunos: 
rayron magalhaes

# 2-1 Método que escolhe qual Activity será a próxima de acordo com a opção selecionada

```packages/apps/Settings/src/com/android/settings/password/ScreenLockType.java```

<img width="951" height="1039" alt="image" src="https://github.com/user-attachments/assets/65d317a3-9d48-4264-9e14-b6016bcdefba" />

A atributo quality serve para escolher o tipo de lock screen que será utiliada conforme documentado na imagem a seguir
<img width="961" height="1037" alt="image" src="https://github.com/user-attachments/assets/4d7cd9d1-27fd-4a5a-820b-95f736b09823" />


