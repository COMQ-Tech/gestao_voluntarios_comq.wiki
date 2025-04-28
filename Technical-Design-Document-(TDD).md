<html><head></head><body><h1>Technical Design Document (TDD)</h1>
<h2>MVP Sistema de Gestão de Horas para ONG COMQ</h2>
<h3>1. Introdução</h3>
<p>Este documento descreve o design técnico do MVP de uma aplicação web destinada à gestão de horas trabalhadas por voluntários da ONG COMQ.</p>
<h3>2. Objetivo</h3>
<p>Desenvolver uma aplicação web simples para permitir aos voluntários cadastrarem horas trabalhadas e aos líderes de GT aprová-las ou reprová-las.</p>
<h3>3. Escopo</h3>
<ul>
<li>
<p>Autenticação e gerenciamento de perfis (Volunteer e Team Leader).</p>
</li>
<li>
<p>Cadastro de horas com data e hora de início, data e hora final e descrição da atividade.</p>
</li>
<li>
<p>Avaliação e aprovação/reprovação das horas cadastradas.</p>
</li>
</ul>
<h3>4. Arquitetura Técnica</h3>
<ul>
<li>
<p>Frontend: Remix.run (React framework para full-stack web apps).</p>
</li>
<li>
<p>Backend: Integrado ao Remix (Actions e Loaders).</p>
</li>
<li>
<p>Banco de Dados: Firebase Firestore.</p>
</li>
<li>
<p>Autenticação: Firebase Authentication.</p>
</li>
<li>
<p>Hospedagem: Firebase Hosting.</p>
</li>
</ul>
<h3>5. Estrutura de Dados (Firestore)</h3>
<pre>
<code>
Collection: users
- id (auto generated)
- name (string)
- email (string)
- role (volunteer | team_leader)
- created_at (timestamp)
</code>

<code>
Collection: work_logs
- id (auto generated)
- user_id (reference to users)
- start_time (timestamp)
- end_time (timestamp)
- description (string)
- status (pending | approved | rejected)
- reviewed_by (reference to users)
- review_date (timestamp)
- created_at (timestamp)
</code>
</pre>
<h3>6. Endpoints e Ações (Remix Loaders e Actions)</h3>

Método | Rota | Descrição
-- | -- | --
POST | /login | Autenticação de usuários via Firebase
POST | /work-logs | Cadastro de horas
GET | /work-logs | Listagem de horas do voluntário
GET | /work-logs/pending | Listagem de horas pendentes para líderes
PUT | /work-logs/:id/approve | Aprovar hora
PUT | /work-logs/:id/reject | Reprovar hora


<h3>7. Frontend Componentes Principais (Remix)</h3>
<ul>
<li>
<p>Login Page (/login)</p>
</li>
<li>
<p>Volunteer Dashboard (/volunteer/dashboard)</p>
<ul>
<li>
<p>Work log submission form</p>
</li>
<li>
<p>List of submitted work logs</p>
</li>
</ul>
</li>
<li>
<p>Team Leader Dashboard (/team-leader/dashboard)</p>
<ul>
<li>
<p>List of pending work logs for approval/rejection</p>
</li>
</ul>
</li>
</ul>
<h3>8. Segurança</h3>
<ul>
<li>
<p>Autenticação via Firebase Authentication (email e senha).</p>
</li>
<li>
<p>Firestore Security Rules para separar permissões de voluntários e líderes.</p>
</li>
<li>
<p>Proteção de rotas no Remix com verificação de autenticação.</p>
</li>
</ul>
<h3>9. Considerações Adicionais</h3>
<ul>
<li>
<p>O design deve ser responsivo.</p>
</li>
<li>
<p>Uso de TailwindCSS para estilização rápida e moderna.</p>
</li>
<li>
<p>Monitoramento e Analytics opcionais usando Firebase Analytics.</p>
</li>
<li>
<p>Logs básicos via Firebase Console.</p>
</li>
</ul></body></html>