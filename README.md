
<link href="https://fonts.googleapis.com/css2?family=C64+Pro+Mono&display=swap" rel="stylesheet">
<div align="center">
  <img width=100% src="https://github.com/MipoRepo/MipoRepo/blob/main/heading_picture.png"  />
</div>


###

<h1 align="left">Hey 👋 What's up?</h1>

###

<p align="left">This space "MipoRepo" will grow as I grow — line by line, idea by idea. 🌱</p>
<p align="left">Maybe one day there will be something meaningful here. ✨</p>

<h2 align="left">Agentic Software Development 2026</h2>

In 2026 I’ve focused on building agentic software projects with Claude Code, leveraging LLM‑powered agent models and modern development components, while also completing AWS Cloud Practitioner certification training covering cloud architecture, security, migration, and specialized services.

## Software Development Studies Deepened at JAMK in 2025
[JAMK University of Applied Sciences](https://www.jamk.fi)

I was studying software development and working together with six colleagues on developing a PrestaShop e-commerce platform last year. The solution was deployed on cloud-based Linux machines and utilized Docker container technology for scalability and maintainability.
**Team sites:**   
- [Team site](https://site-42c0a9.pages.labranet.jamk.fi/)  

###

<h2 align="left">About me</h2>

###

<p align="left">Creating bugs since 1984<br>I'm diving into AI-powered full-stack development not just to build apps — but to deepen my inner mental understanding. By creating intelligent systems that reflect and decode my inner world, one bug at a time, I'm learning to strengthen my mental resilience. And if I happen to become a true nerd along the way... well, that's just a bonus.<br>Goals: To Be Good!<br>Fun fact: Not so good yet... but working on it.</p>

###



###

<div align="left">
<a href="https://gitlab.com/users/MipoRepo/projects" target="_blank">MipoRepo GitLab – Some study materials and project works.</a>
</div>

###

###

<h2 align="right">?</h2>
<h3>"The good old days of the 80s, a riddle."</h3>


<pre>
.org $0801
.byte $9e, $32, $30, $36, $36, $00, $00

s:
  ldx #$00

p_h:
  lda h, x
  beq p_c
  jsr $ffd2
  inx
  jmp p_h

p_c:
  ldx #$00
  lda #$0d
  jsr $ffd2
  lda #$0a
  jsr $ffd2

p_c_l:
  lda c, x
  beq p_m
  jsr $ffd2
  inx
  jmp p_c_l

p_m:
  ldx #$00
  lda #$0d
  jsr $ffd2
  lda #$0a
  jsr $ffd2

p_m_l:
  lda m, x
  beq end
  jsr $ffd2
  inx
  jmp p_m_l

end:
  rts

h:
  .byte $48, $65, $6c, $6c, $6f, $20, $57, $6f, $72, $6c, $64, $21, $00
c:
  .byte $43, $68, $65, $65, $72, $73, $2c, $00
m:
  .byte $4d, $69, $6b, $6b, $6f, $21, $00

 </pre>
 </body>
</html>
  
</div>

