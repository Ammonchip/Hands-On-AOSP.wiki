# 2 Método que escolhe qual Activity será a próxima de acordo com a opção selecionada

Esse papel é do método:

return setUnlockMethod(key);

Função dele:
Ele analisa qual item de menu (pattern, PIN, password, etc.) o usuário clicou e, conforme a key, escolhe qual activity iniciar em seguida (por exemplo ChooseLockPattern.class se for padrão, ou ChooseLockPassword.class se for senha).

O método updateUnlockMethodAndFinish(int quality, boolean disabled, boolean chooseLockSkipped) é o responsável direto por iniciar a próxima Activity.
Ele valida se o usuário confirmou a senha anterior, determina o tipo de bloqueio selecionado e cria o Intent correto usando getIntentForUnlockMethod().
Por fim, executa o comando startActivityForResult(intent, ...), que efetivamente abre a tela de configuração correspondente (como ChooseLockPattern.java para o padrão ou ChooseLockPassword.java para o PIN/senha)


<img width="1920" height="1080" alt="funcao_tela_bloq" src="https://github.com/user-attachments/assets/9c5dbbe3-3ae9-4836-97dd-dcaa02b03716" />

alunos: 
rayron magalhaes

