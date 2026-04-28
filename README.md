# Registro da Semana 8 — Aula 1
### Introdução ao Armazenamento de Dados Mobile

```
Escola Manoel Ignácio · Desenvolvimento de Sistemas · 2ª série B · 2026
Programação Mobile · 2º Bimestre · Prof. Sérgio Gabriel Maia de Carvalho
```

---

## Contexto

Imagine que você está desenvolvendo um app de lista de tarefas. O usuário cadastra uma atividade importante — mas o celular descarrega. Quando ele liga o aparelho novamente, os dados **precisam estar lá**.

O problema está na **Memória RAM**: ela é *volátil*, ou seja, apaga tudo assim que o app é encerrado ou o dispositivo reinicia. Para garantir que os dados sobrevivam entre sessões, precisamos de uma camada de **armazenamento persistente**.

Nesta aula vamos usar o **SharedPreferences**, a solução nativa do Android para salvar pequenas informações em pares de chave-valor — como o nome do usuário ou preferências de interface — de forma simples e sem necessidade de banco de dados.

### Quando usar SharedPreferences?

| ✅ Ideal para | ❌ Não use para |
|---|---|
| Nome do usuário | Listas longas de dados |
| Tema (claro/escuro) | Senhas ou tokens sensíveis |
| Último nível do jogo | Dados relacionais (use Room) |
| Preferências de notificação | Arquivos grandes (use File/Storage) |

---

## Atividade Prática

**Objetivo:** Criar um app Android com uma tela que permita digitar um nome, salvá-lo com `SharedPreferences` e recuperá-lo — mesmo após fechar o app completamente.

### Resultado esperado

```
┌──────────────────────────────────────┐
│                                      │
│   Preferências do Usuário            │
│                                      │
│   Digite seu nome:                   │
│   ┌──────────────────────────────┐   │
│   │ João da Silva                │   │
│   └──────────────────────────────┘   │
│                                      │
│   ┌─────────────┐ ┌──────────────┐   │
│   │   SALVAR    │ │   CARREGAR   │   │
│   └─────────────┘ └──────────────┘   │
│                                      │
│   Nome salvo: João da Silva          │
│                                      │
└──────────────────────────────────────┘
```

---

## Passo 1 — Criar o Projeto no Android Studio

1. Abra o **Android Studio**
2. Clique em **New Project**
3. Selecione o template **Empty Views Activity**
4. Preencha as configurações:

| Campo | Valor |
|---|---|
| **Name** | `AppSalvarNome` |
| **Package name** | `com.seunome.salvar` |
| **Save location** | À sua escolha |
| **Language** | `Kotlin` |
| **Minimum SDK** | `API 24 — Android 7.0 (Nougat)` |

5. Clique em **Finish** e aguarde o Gradle sincronizar

> 💡 Se aparecer uma notificação pedindo para atualizar o Gradle Plugin, pode aceitar.

---

## Passo 2 — Montar o Layout XML

Abra o arquivo em:

```
app > res > layout > activity_main.xml
```

No canto superior direito do editor de layout, clique na aba **Code** para editar o XML diretamente. Apague todo o conteúdo existente e cole o código abaixo:

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="24dp"
    android:gravity="center_horizontal">

    <!-- Título da tela -->
    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Preferências do Usuário"
        android:textSize="22sp"
        android:textStyle="bold"
        android:layout_marginTop="32dp"
        android:layout_marginBottom="32dp" />

    <!-- Rótulo do campo -->
    <TextView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Digite seu nome:"
        android:textSize="16sp"
        android:layout_marginBottom="8dp" />

    <!-- Campo de texto -->
    <EditText
        android:id="@+id/editTextNome"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Ex: João da Silva"
        android:inputType="textPersonName"
        android:layout_marginBottom="24dp" />

    <!-- Botões lado a lado -->
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        android:gravity="center"
        android:layout_marginBottom="32dp">

        <Button
            android:id="@+id/btnSalvar"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:text="Salvar"
            android:layout_marginEnd="8dp" />

        <Button
            android:id="@+id/btnCarregar"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:layout_marginStart="8dp"
            android:text="Carregar" />

    </LinearLayout>

    <!-- Texto que exibe o resultado -->
    <TextView
        android:id="@+id/textViewResultado"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Nome salvo: (nenhum ainda)"
        android:textSize="16sp"
        android:gravity="center" />

</LinearLayout>
```

> 💡 Após colar, clique na aba **Design** para confirmar que os elementos aparecem corretamente no preview.

### O que cada elemento faz

| ID | Tipo | Função |
|---|---|---|
| `editTextNome` | `EditText` | Campo onde o usuário digita o nome |
| `btnSalvar` | `Button` | Aciona a gravação no SharedPreferences |
| `btnCarregar` | `Button` | Lê e exibe o nome salvo |
| `textViewResultado` | `TextView` | Mostra o nome recuperado na tela |

---

## Passo 3 — Escrever a Lógica em Kotlin

Abra o arquivo em:

```
app > java > com.seunome.salvar > MainActivity.kt
```

Substitua todo o conteúdo pelo código abaixo:

```kotlin
// Nome Completo do Aluno — SUBSTITUA PELO SEU NOME AQUI

package com.seunome.salvar

import android.content.Context
import android.os.Bundle
import android.widget.Button
import android.widget.EditText
import android.widget.TextView
import android.widget.Toast
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity() {

    // Constantes para evitar erros de digitação ao salvar e recuperar
    private val CHAVE_NOME = "nome_usuario"
    private val ARQUIVO_PREFS = "config_user"

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        // --- Conectando os elementos do XML ao Kotlin ---
        val editTextNome      = findViewById<EditText>(R.id.editTextNome)
        val btnSalvar         = findViewById<Button>(R.id.btnSalvar)
        val btnCarregar       = findViewById<Button>(R.id.btnCarregar)
        val textViewResultado = findViewById<TextView>(R.id.textViewResultado)

        // --- Acessando o SharedPreferences ---
        // MODE_PRIVATE = somente este app pode ler este arquivo
        val pref = getSharedPreferences(ARQUIVO_PREFS, Context.MODE_PRIVATE)

        // --- Lógica do botão SALVAR ---
        btnSalvar.setOnClickListener {
            val nome = editTextNome.text.toString().trim()

            if (nome.isEmpty()) {
                Toast.makeText(this, "Digite um nome antes de salvar!", Toast.LENGTH_SHORT).show()
                return@setOnClickListener
            }

            // Editor permite modificar o arquivo de preferências
            val editor = pref.edit()
            editor.putString(CHAVE_NOME, nome)  // grava o par chave → valor
            editor.apply()                       // persiste em disco (assíncrono)

            Toast.makeText(this, "Nome salvo com sucesso!", Toast.LENGTH_SHORT).show()
        }

        // --- Lógica do botão CARREGAR ---
        btnCarregar.setOnClickListener {
            // O segundo parâmetro é o valor padrão caso a chave não exista
            val nomeSalvo = pref.getString(CHAVE_NOME, null)

            if (nomeSalvo != null) {
                textViewResultado.text = "Nome salvo: $nomeSalvo"
                editTextNome.setText(nomeSalvo) // preenche o campo também
            } else {
                textViewResultado.text = "Nenhum nome salvo ainda."
                Toast.makeText(this, "Nenhum dado encontrado.", Toast.LENGTH_SHORT).show()
            }
        }
    }
}
```

### Entendendo o SharedPreferences linha a linha

```kotlin
// 1. ACESSAR — abre (ou cria) o arquivo de preferências
val pref = getSharedPreferences("config_user", Context.MODE_PRIVATE)

// 2. SALVAR — é necessário um Editor para fazer alterações
val editor = pref.edit()
editor.putString("nome_usuario", "João")  // chave, valor
editor.apply()   // grava em segundo plano — não trava a UI ✅
// editor.commit() também funciona, mas é síncrono — evite na thread principal ⚠️

// 3. RECUPERAR — lê diretamente do objeto pref
val nome = pref.getString("nome_usuario", null)
// null = valor padrão caso a chave ainda não tenha sido gravada
```

> ⚠️ **`apply()` vs `commit()`**
> - `apply()` → grava em segundo plano, não trava a tela. **Use sempre este.**
> - `commit()` → grava na mesma thread, pode causar lentidão perceptível.

---

## Passo 4 — Executar e Testar

### Criando o Emulador (se ainda não tiver)

1. Na barra lateral direita do Android Studio, clique em **Device Manager**
2. Clique em **Create Device**
3. Escolha **Pixel 6** → **Next**
4. Selecione uma imagem de sistema (ex: **API 34, Google Play**) → **Next** → **Finish**
5. Com o emulador criado, clique no botão **▶ Run** (ou `Shift + F10`)

### Roteiro de Teste — siga na ordem

```
1. Digite seu nome no campo de texto
2. Toque em "SALVAR"
      → Deve aparecer o Toast: "Nome salvo com sucesso!"
3. Feche o app completamente
      Emulador: botão Recentes (quadrado) → deslize o app para fora
      Celular:  mesmo procedimento
4. Abra o app novamente
5. Toque em "CARREGAR"
      → Seu nome deve aparecer no TextView sem ter digitado nada ✅
```

---

## Checklist antes de Enviar

- [ ] A **primeira linha** do `MainActivity.kt` é um comentário com seu nome completo
- [ ] O app **compila sem erros** (sem sublinhados vermelhos)
- [ ] O botão **Salvar** exibe o Toast de confirmação
- [ ] O botão **Carregar** exibe o nome mesmo após fechar o app completamente
- [ ] O campo `editTextNome` é preenchido automaticamente ao carregar

---

## Envio ✈️

Faça o envio pela plataforma **Educação Profissional Paulista**:
🔗 [educacaoprofissional.educacao.sp.gov.br](https://educacaoprofissional.educacao.sp.gov.br/)

Escolha **uma** das opções abaixo:

| Opção | O que enviar |
|---|---|
| **A** | Print do emulador/celular com o nome carregado na tela |
| **B** | Arquivo `MainActivity.kt` |
| **C** | Código XML (`activity_main.xml`) + Kotlin (`MainActivity.kt`) colados no campo de texto da plataforma |

> 🔴 **Identificação obrigatória:** a **primeira linha** do `MainActivity.kt` deve ser um comentário com seu nome completo.
>
> ```kotlin
> // Maria Aparecida dos Santos
> ```

---

## Referências

- [SharedPreferences — Android Developers](https://developer.android.com/training/data-storage/shared-preferences?hl=pt-br)
- [Ciclo de vida da Activity — Android Developers](https://developer.android.com/guide/components/activities/activity-lifecycle?hl=pt-br)
- [Material Digital — Educação Profissional SP](https://educacaoprofissional.educacao.sp.gov.br/)
