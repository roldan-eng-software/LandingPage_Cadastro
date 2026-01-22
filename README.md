# Meu Bairro - Landing Page

Landing page para cadastro de prestadores de serviços na plataforma Meu Bairro.

## Configuração do Formspree

1. **Criar conta no Formspree**:
   - Acesse [formspree.io](https://formspree.io)
   - Crie uma conta gratuita

2. **Criar novo formulário**:
   - Clique em "New Form"
   - Dê um nome: "Cadastro Meu Bairro"
   - Configure as regras de segurança se desejar

3. **Obter o Form ID**:
   - Após criar, você receberá uma URL como: `https://formspree.io/f/xyz123abc`
   - Copie apenas o ID: `xyz123abc`

4. **Atualizar o HTML**:
   - Abra o arquivo `index.html`
   - Localize a linha: `action="https://formspree.io/f/SEU_FORM_ID"`
   - Substitua `SEU_FORM_ID` pelo ID obtido

5. **Testar**:
   - Suba o site para o Vercel
   - Faça um teste de envio
   - Verifique os dados no painel do Formspree

## Campos do Formulário

O formulário envia os seguintes campos:
- `nome`: Nome completo
- `whatsapp`: WhatsApp
- `servico`: Serviço principal
- `outro_servico`: Especificação do serviço (quando "outro" é selecionado)
- `bairro`: Bairro
- `cidade`: Cidade
- `email`: Email (opcional)

## Deploy no Vercel

1. Conecte seu repositório Git ao Vercel
2. Ou arraste a pasta para o Vercel (deploy manual)
3. O site estará online automaticamente

## Recursos

- ✅ Design responsivo
- ✅ Formulário com validação
- ✅ Campo dinâmico para "outro serviço"
- ✅ Mensagens de sucesso/erro
- ✅ SEO otimizado
- ✅ Meta tags para redes sociais
