<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=24&pause=1000&color=777BB4&center=true&vCenter=true&width=980&lines=Analista+de+Sistemas+%7C+Desenvolvedor+de+Software;PHP+%7C+Laravel+%7C+Livewire+(SSR);Node.js+%7C+Java+%7C+C%2FC%2B%2B+%7C+Python;Suporte+t%C3%A9cnico+%7C+Infraestrutura" alt="Animated professional headline" />
</div>

<h1 align="center">Ethan Liam Jensen Barreto</h1>

<p align="center">
  <em>Registro civil atual: Reinaldo Barreto — alteração de nome em andamento.</em>
</p>

<p align="center">
  <strong>Analista de Sistemas • Desenvolvedor de Software</strong>
</p>

<p align="center">
  Desenvolvimento de aplicações web e sistemas com <strong>PHP + Laravel</strong> (incluindo
  <strong>SSR com Livewire</strong>), <strong>Node.js</strong>, <strong>Java</strong>,
  <strong>C/C++</strong> e <strong>Python</strong> — somando experiência em
  <strong>suporte técnico e infraestrutura</strong>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PHP-Laravel-777BB4?style=for-the-badge&logo=laravel&logoColor=white" alt="PHP Laravel" />
  <img src="https://img.shields.io/badge/Livewire-SSR-FB70A9?style=for-the-badge" alt="Livewire SSR" />
  <img src="https://img.shields.io/badge/Node.js-Backend-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Java-Backend-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/C%2FC%2B%2B-Systems-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C/C++" />
  <img src="https://img.shields.io/badge/Python-Automation_%26_Data-3776AB?style=for-the-badge&logo=python&logoColor=FFD343" alt="Python" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Focus-Web_%26_Systems_Development-1D9E7A?style=flat-square" alt="Focus" />
  <img src="https://img.shields.io/badge/Architecture-Clean_%7C_MVC_%7C_DDD_%7C_SOLID-1A365D?style=flat-square" alt="Architecture" />
  <img src="https://img.shields.io/badge/Experience-Support_%26_Infrastructure-244B73?style=flat-square" alt="Support and infrastructure" />
  <img src="https://img.shields.io/badge/Delivery-SSR_%7C_APIs_%7C_Automation-FFD343?style=flat-square&logoColor=0D1117" alt="Delivery" />
</p>

<table>
  <tr>
    <td width="66%" valign="top">
      <h2>Do backend ao sistema completo</h2>
      <p>
        Desenvolvo sistemas com <b>PHP e Laravel</b>, usando <b>Livewire</b> para renderização no servidor
        (SSR) e interfaces reativas sem sair do ecossistema PHP. Também trabalho com <b>Node.js</b> e
        <b>Java</b> na construção de backends e serviços, com <b>C/C++</b> quando o requisito pede
        desempenho e proximidade do hardware, e com <b>Python</b> para automação, integrações e análise de dados.
      </p>
      <p>
        Minha base em <b>suporte técnico e infraestrutura</b> dá uma visão de ponta a ponta: entendo o
        código, o servidor, a rede e o usuário. Isso ajuda a entregar sistemas que funcionam de verdade em
        produção — com <b>SSR</b>, APIs, banco de dados, deploy e manutenção.
      </p>
    </td>
    <td width="34%" align="center" valign="top">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/laravel/laravel-original.svg" width="150" alt="Laravel" />
      <br />
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/php/php-original.svg" width="120" alt="PHP" />
    </td>
  </tr>
</table>

## `whoami.php`

```php
<?php

final class Developer
{
    public string $role = 'Analista de Sistemas • Desenvolvedor de Software';

    /** @var string[] */
    public array $languages = ['PHP', 'JavaScript', 'TypeScript', 'Java', 'C', 'C++', 'Python', 'SQL'];

    /** @var string[] */
    public array $phpStack = [
        'Laravel',
        'Livewire (SSR)',
        'Blade',
        'Inertia',
        'Eloquent',
        'Composer',
        'Pest',
        'PHPUnit',
    ];

    /** @var string[] */
    public array $otherStacks = ['Node.js', 'NestJS', 'Express', 'Spring Boot', 'FastAPI', 'Django'];

    /** @var string[] */
    public array $infrastructure = ['Linux', 'Docker', 'Nginx', 'Redes', 'Suporte técnico', 'CI/CD'];

    public function focus(): array
    {
        return [
            'web'           => 'PHP + Laravel (SSR com Livewire)',
            'backends'      => 'Node.js, Java, Python',
            'low_level'     => 'C/C++',
            'databases'     => 'MySQL, PostgreSQL, SQLite, MongoDB, Redis',
            'infra_support' => 'Linux, Docker, Nginx, atendimento técnico',
        ];
    }
}

$developer = new Developer();
```

## `whoami.py`

```python
from dataclasses import dataclass, field


@dataclass
class Developer:
    role: str = "Analista de Sistemas • Desenvolvedor de Software"
    languages: list[str] = field(default_factory=lambda: [
        "PHP", "JavaScript", "TypeScript", "Java", "C", "C++", "Python", "SQL",
    ])
    php_stack: list[str] = field(default_factory=lambda: [
        "Laravel", "Livewire (SSR)", "Blade", "Inertia", "Eloquent", "Composer", "Pest", "PHPUnit",
    ])
    other_stacks: list[str] = field(default_factory=lambda: [
        "Node.js", "NestJS", "Express", "Spring Boot", "FastAPI", "Django",
    ])
    infrastructure: list[str] = field(default_factory=lambda: [
        "Linux", "Docker", "Nginx", "Redes", "Suporte técnico", "CI/CD",
    ])

    def focus(self) -> dict[str, str]:
        return {
            "web": "PHP + Laravel (SSR com Livewire)",
            "backends": "Node.js, Java, Python",
            "low_level": "C/C++",
            "databases": "MySQL, PostgreSQL, SQLite, MongoDB, Redis",
            "infra_support": "Linux, Docker, Nginx, atendimento técnico",
        }


developer = Developer()
```

## PHP + Laravel com SSR

PHP é uma das minhas bases principais. Com **Laravel** construo aplicações completas — rotas, regras
de negócio, autenticação, filas, testes e frontend integrado. Com **Livewire** e **Inertia** entrego
**SSR** (renderização no servidor) com interatividade no navegador, unindo produtividade, validação no
servidor e bom SEO.

<p align="center">
  <img src="https://skillicons.dev/icons?i=php,laravel,mysql,tailwind,vue,js,ts,html,css,git,github,docker,linux,vscode&perline=14" alt="PHP and web stack" />
</p>

## Core technologies

<p align="center">
  <img src="https://skillicons.dev/icons?i=nodejs,nestjs,java,spring,cpp,c,python,fastapi,django,postgres,mongodb,redis,nginx,aws&perline=14" alt="Backend and multi-language stack" />
</p>

<table>
  <tr>
    <td width="170"><strong>Languages</strong></td>
    <td>
      <img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP" />
      <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=111111" alt="JavaScript" />
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
      <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
      <img src="https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white" alt="C" />
      <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" />
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=FFD343" alt="Python" />
      <img src="https://img.shields.io/badge/SQL-0D1117?style=flat-square&logo=postgresql&logoColor=FFD343" alt="SQL" />
      <img src="https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML" />
      <img src="https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS" />
      <img src="https://img.shields.io/badge/Bash-121011?style=flat-square&logo=gnubash&logoColor=white" alt="Bash" />
    </td>
  </tr>
  <tr>
    <td><strong>PHP &amp; Web</strong></td>
    <td>
      <img src="https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Laravel" />
      <img src="https://img.shields.io/badge/Livewire_(SSR)-FB70A9?style=flat-square" alt="Livewire SSR" />
      <img src="https://img.shields.io/badge/Blade-FF2D20?style=flat-square" alt="Blade" />
      <img src="https://img.shields.io/badge/Inertia-9553E9?style=flat-square" alt="Inertia" />
      <img src="https://img.shields.io/badge/Eloquent-FF2D20?style=flat-square" alt="Eloquent" />
      <img src="https://img.shields.io/badge/Composer-885630?style=flat-square&logo=composer&logoColor=white" alt="Composer" />
      <img src="https://img.shields.io/badge/Pest-A32C8A?style=flat-square" alt="Pest" />
      <img src="https://img.shields.io/badge/PHPUnit-8892BF?style=flat-square" alt="PHPUnit" />
      <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
      <img src="https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white" alt="Vue.js" />
      <img src="https://img.shields.io/badge/Alpine.js-8BC0D0?style=flat-square&logo=alpinedotjs&logoColor=111111" alt="Alpine.js" />
    </td>
  </tr>
  <tr>
    <td><strong>Backend</strong></td>
    <td>
      <img src="https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
      <img src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white" alt="NestJS" />
      <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express" />
      <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" />
      <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
      <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" alt="Django" />
      <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" />
      <img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white" alt="RabbitMQ" />
    </td>
  </tr>
  <tr>
    <td><strong>Databases</strong></td>
    <td>
      <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
      <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
      <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" />
      <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB" />
      <img src="https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white" alt="MariaDB" />
      <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square" alt="SQL Server" />
      <img src="https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=oracle&logoColor=white" alt="Oracle" />
    </td>
  </tr>
  <tr>
    <td><strong>Infra &amp; Ops</strong></td>
    <td>
      <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=111111" alt="Linux" />
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
      <img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white" alt="Nginx" />
      <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
      <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />
      <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=FF9900" alt="AWS" />
      <img src="https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" alt="Azure" />
      <img src="https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Google Cloud" />
      <img src="https://img.shields.io/badge/Render-111111?style=flat-square&logo=render&logoColor=white" alt="Render" />
      <img src="https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white" alt="Railway" />
    </td>
  </tr>
  <tr>
    <td><strong>APIs</strong></td>
    <td>
      <img src="https://img.shields.io/badge/REST_API-1A365D?style=flat-square" alt="REST API" />
      <img src="https://img.shields.io/badge/Sanctum-FF2D20?style=flat-square" alt="Laravel Sanctum" />
      <img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT" />
      <img src="https://img.shields.io/badge/OAuth-4285F4?style=flat-square" alt="OAuth" />
      <img src="https://img.shields.io/badge/OpenAPI-6BA539?style=flat-square" alt="OpenAPI" />
      <img src="https://img.shields.io/badge/WebSockets-0D1117?style=flat-square" alt="WebSockets" />
      <img src="https://img.shields.io/badge/GraphQL-E10098?style=flat-square&logo=graphql&logoColor=white" alt="GraphQL" />
    </td>
  </tr>
  <tr>
    <td><strong>Architecture</strong></td>
    <td>
      <img src="https://img.shields.io/badge/MVC-1A365D?style=flat-square" alt="MVC" />
      <img src="https://img.shields.io/badge/Clean_Architecture-1A365D?style=flat-square" alt="Clean Architecture" />
      <img src="https://img.shields.io/badge/DDD-2D3748?style=flat-square" alt="Domain-Driven Design" />
      <img src="https://img.shields.io/badge/SOLID-4A5568?style=flat-square" alt="SOLID" />
      <img src="https://img.shields.io/badge/Repository_Pattern-3776AB?style=flat-square" alt="Repository Pattern" />
      <img src="https://img.shields.io/badge/Service_Layer-244B73?style=flat-square" alt="Service Layer" />
      <img src="https://img.shields.io/badge/Dependency_Injection-0F766E?style=flat-square" alt="Dependency Injection" />
      <img src="https://img.shields.io/badge/Microservices-95C11E?style=flat-square" alt="Microservices" />
    </td>
  </tr>
</table>

## Desenvolvimento, suporte e infraestrutura

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>Web &amp; Sistemas</h3>
      <p>Aplicações completas com PHP/Laravel e SSR via Livewire, APIs REST, autenticação, painéis administrativos, regras de negócio e integração de frontend.</p>
    </td>
    <td width="33%" valign="top">
      <h3>Backends &amp; Linguagens</h3>
      <p>Serviços e APIs em Node.js, Java (Spring Boot) e Python; soluções em C/C++ quando o desempenho e o nível de sistema são requisitos.</p>
    </td>
    <td width="33%" valign="top">
      <h3>Infra &amp; Suporte</h3>
      <p>Linux, Docker, Nginx, redes, deploy e CI/CD. Atendimento técnico e resolução de problemas com visão de ponta a ponta entre código, servidor e usuário.</p>
    </td>
  </tr>
</table>

## Automação, dados e SQL com Python

Python entra como apoio forte para automação, integrações e análise de dados — sempre conectado ao
resto do stack.

- Automação de planilhas, PDFs, relatórios e conversão de arquivos
- Pipelines ETL, tarefas agendadas, bots internos e integrações entre sistemas
- Análise de dados, estatística descritiva e KPIs operacionais
- SQL para modelagem relacional, otimização de consultas e visão de negócio

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,pandas,fastapi,django,postgres,mysql,sqlite&perline=7" alt="Python, data and SQL" />
</p>

- Consultas complexas, joins, views e modelagem relacional
- Índices, normalização e consistência transacional
- Procedures, tuning de performance e diagnósticos de consulta

## Projetos em destaque

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>PHP + Laravel (SSR com Livewire)</h3>
      <p>Aplicações web com Laravel, Livewire (SSR), Blade, Eloquent, autenticação e banco de dados MySQL — do backend à interface.</p>
      <p><a href="https://ethanliamjensen.github.io/portfolio-reinaldo/" target="_blank" rel="noreferrer">Abrir portfólio</a></p>
    </td>
    <td width="50%" valign="top">
      <h3>Node.js / NestJS APIs</h3>
      <p>APIs REST em Node.js e NestJS com validação, autenticação e estrutura em camadas.</p>
      <p><a href="https://github.com/ethanliamjensen?tab=repositories" target="_blank" rel="noreferrer">Ver repositórios</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>FastAPI CRUD API (Python)</h3>
      <p>API REST CRUD com OpenAPI/Swagger, validação com Pydantic e endpoints objetivos.</p>
      <p><a href="./projects/fastapi-crud-api">Abrir template</a></p>
    </td>
    <td width="50%" valign="top">
      <h3>Django + DRF CRUD API (Python)</h3>
      <p>API REST CRUD com Model, Serializer, ViewSet e Router (Django REST Framework).</p>
      <p><a href="./projects/django-drf-crud-api">Abrir template</a></p>
    </td>
  </tr>
</table>

## GitHub analytics

<div align="center">
  <img src="https://raw.githubusercontent.com/ethanliamjensen/ethanliamjensen/output/metrics.svg" width="100%" alt="GitHub metrics" />
</div>

<div align="center">
  <img src="https://streak-stats.demolab.com?user=ethanliamjensen&theme=transparent&background=0D1117&ring=777BB4&fire=FFD343&currStreakLabel=4C8CCB&sideLabels=E6EDF3&currStreakNum=E6EDF3&dates=8BA3C1&sideNums=E6EDF3&stroke=244B73&border=244B73" height="180" alt="GitHub streak" />
</div>

<div align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=ethanliamjensen&hide_border=true&bg_color=0D1117&color=E6EDF3&line=777BB4&point=FFD343&area=true&area_color=1D9E7A&title_color=4C8CCB" width="100%" alt="Contribution graph" />
</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ethanliamjensen/ethanliamjensen/output/snake.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ethanliamjensen/ethanliamjensen/output/snake-light.svg" />
  <img src="https://raw.githubusercontent.com/ethanliamjensen/ethanliamjensen/output/snake.svg" width="100%" alt="Animated contribution snake" />
</picture>

## Prioridades atuais

- Desenvolver aplicações web com PHP + Laravel (SSR via Livewire)
- Construir e integrar backends em Node.js, Java e Python
- Unir desenvolvimento e infraestrutura no dia a dia de suporte técnico
- Aplicar arquitetura limpa, MVC, boas práticas e código sustentável
- Entregar sistemas que funcionam em produção, com banco de dados, deploy e manutenção

## Contact

<p align="center">
  <a href="mailto:ethan.liam.jensen.bs@gmail.com">
    <img src="https://img.shields.io/badge/Email-ethan.liam.jensen.bs%40gmail.com-777BB4?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://www.linkedin.com/in/ethanliamjensen/">
    <img src="https://img.shields.io/badge/LinkedIn-Ethan_Liam_Jensen-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://github.com/ethanliamjensen">
    <img src="https://img.shields.io/badge/GitHub-@ethanliamjensen-0D1117?style=for-the-badge&logo=github&logoColor=FFD343" alt="GitHub" />
  </a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=ethanliamjensen&label=PROFILE+VIEWS&color=777BB4&style=for-the-badge" alt="Profile views" />
</p>
