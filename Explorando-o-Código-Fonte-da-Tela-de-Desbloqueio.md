## 1-1 

### 1-1-1 Como Descobrimos
Pesquisamos "Enter your pattern", em seguidas fomos vendos os resultados que não estavam no projeto "Car".
Até que por fim descobrimos o arquivo no seguinte path: 
```
frameworks/base/packages/SystemUI/res-keyguard/values/strings.xml
```

<img width="1910" height="907" alt="Screenshot_20251104_194221" src="https://github.com/user-attachments/assets/924acaec-51ba-4759-b742-d97b59810663" />


### 1-1-2 Tradução em Português
Notamos a estrutura do path : ```frameworks/base/packages/SystemUI/res-keyguard/values/strings.xml``` e suspeitamos que o diretório res-keyguard tivesse os diretórios correspondentes de todas os outros idiomas, notamos que um diretório tinha ```pt-rBr``` e usando a tag ```keyguard_enter_your_pattern``` rapidamente localizamos a mensagem correta.
<img width="1592" height="911" alt="h2" src="https://github.com/user-attachments/assets/9281e474-9679-4658-97ba-1ccfa7c338f8" />


### 1-1-3 Contribuidores
- Rayron Magalhaes
- Arthur Silva Matias
- Paulo Vitor de Castro Freitas

## 1-2
```
<string name="lock_settings_picker_update_lock_title">Choose a new screen lock</string>
```

