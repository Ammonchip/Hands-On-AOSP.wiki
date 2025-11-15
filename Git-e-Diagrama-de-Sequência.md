## 5.1 Criação do bash
### Responsáveis:
- Paulo Vitor de Castro Freitas

## 5.2 Configuração do repositório git
### Responsáveis:

- Paulo Vitor de Castro Freitas

## 5.3 Diagrama de sequência

<img width="894" height="590" alt="diagrama de sequencia" src="https://github.com/user-attachments/assets/4488b3eb-eeb0-47f9-969c-1f1b30e8b794" />


O diagrama mostra como a classe `ChooseLockGeneric` coordena a seleção do método de bloqueio. Ela inicia chamando `setUnlockMethod()` e consulta `ScreenLockType` através do método `fromKey()`. A classe `ScreenLockType` acessa constantes do `DevicePolicyManager` (como `PASSWORD_QUALITY_UNSPECIFIED`, `PASSWORD_QUALITY_SOMETHING`, `PASSWORD_QUALITY_BIOMETRIC_WEAK` e `DEV_TITANS`) para determinar o tipo de bloqueio e retorna essa informação.
Em seguida, `ChooseLockGeneric` executa `updateUnlockMethodAndFinish()`, que invoca `getIntentForUnlockMethod()` e `getLockSmartLampIntent()`. Quando o tipo de bloqueio corresponde ao caso especial dos DevTitans, `ChooseLockGeneric` cria um *intent* específico chamando `ChooseLockDevtitans` via `IntentBuilder()`. Assim, o fluxo termina direcionando o usuário para a tela personalizada fornecida pela classe `ChooseLockDevtitans`.

### Responsáveis:
- Arthur Silva Matias