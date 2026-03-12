// Service details data
const servicesData = {
    'formatacao-windows': {
        title: 'Formatação Windows',
        description: 'Instalação completa do sistema operacional Windows com todos os recursos necessários.',
        items: [
            'Backup de dados (quando solicitado)',
            'Instalação Windows 10/11 original',
            'Atualização de drivers',
            'Instalação de programas essenciais',
            'Configuração de antivírus',
            'Otimização do sistema'
        ]
    },
    'formatacao-linux': {
        title: 'Formatação Linux',
        description: 'Instalação de distribuições Linux para diferentes necessidades.',
        items: [
            'Instalação Ubuntu, Mint, Debian, Fedora',
            'Configuração de particionamento',
            'Instalação de drivers',
            'Configuração de ambiente desktop',
            'Instalação de programas básicos',
            'Suporte a dual boot'
        ]
    },
    'formatacao-mac': {
        title: 'Formatação macOS',
        description: 'Serviço especializado para dispositivos Apple.',
        items: [
            'Backup completo via Time Machine',
            'Reinstalação macOS',
            'Recuperação de dados',
            'Configuração de conta iCloud',
            'Instalação de aplicativos',
            'Configurações de fábrica'
        ]
    },
    'dual-boot': {
        title: 'Dual Boot',
        description: 'Instalação de dois sistemas operacionais no mesmo computador.',
        items: [
            'Particionamento do HD/SSD',
            'Instalação Windows + Linux',
            'Windows + macOS (Hackintosh)',
            'Configuração de boot',
            'Gerenciamento de partições'
        ]
    },
    'limpeza-interna': {
        title: 'Limpeza Interna',
        description: 'Limpeza completa dos componentes internos do computador.',
        items: [
            'Remoção de poeira',
            'Limpeza de ventoinhas',
            'Verificação de conectores',
            'Teste de temperatura',
            'Aplicação de ar comprimido',
            'Inspeção visual completa'
        ]
    },
    'limpeza-software': {
        title: 'Otimização Sistema',
        description: 'Limpeza e otimização do sistema operacional.',
        items: [
            'Remoção de arquivos temporários',
            'Limpeza do registro',
            'Desinstalação de programas indesejados',
            'Configuração de inicialização',
            'Otimização de disco',
            'Melhoria de performance'
        ]
    },
    'troca-thermal': {
        title: 'Troca de Pasta Térmica',
        description: 'Substituição da pasta térmica para melhor dissipação de calor.',
        items: [
            'Remoção da pasta antiga',
            'Aplicação de pasta térmica premium',
            'Limpeza do cooler',
            'Teste de temperatura',
            'Verificação de airflow'
        ]
    },
    'remocao-virus': {
        title: 'Remoção de Vírus',
        description: 'Eliminação de malwares e proteção do sistema.',
        items: [
            'Varredura completa',
            'Remoção de malwares',
            'Remoção de ransomwares',
            'Instalação de antivírus',
            'Configuração de firewall',
            'Verificação de sequestro de dados'
        ]
    },
    'recuperacao-dados': {
        title: 'Recuperação de Dados',
        description: 'Recuperação de arquivos perdidos ou inacessíveis.',
        items: [
            'Recuperação de arquivos deletados',
            'Recuperação de HD corrompido',
            'Recuperação de pen drives',
            'Recuperação de SSD',
            'Restauração de partições',
            'Cópia de segurança'
        ]
    },
    'upgrade': {
        title: 'Upgrade de Hardware',
        description: 'Melhoria dos componentes do seu computador.',
        items: [
            'Troca de HD por SSD',
            'Expansão de memória RAM',
            'Upgrade de processador',
            'Troca de placa de vídeo',
            'Atualização de firmware'
        ]
    },
    'montagem-pc': {
        title: 'Montagem de PC',
        description: 'Montagem personalizada de computador.',
        items: [
            'Montagem gamer',
            'Montagem workstation',
            'Montagem para escritório',
            'Gestão de cabos',
            'Teste de estabilidade',
            'Instalação do sistema'
        ]
    },
    'montagem-computador': {
        title: 'Montagem de Computador',
        description: 'Montagem e configuração completa de computador personalizado.',
        items: [
            'Montagem personalizada',
            'Seleção de componentes',
            'Gestão de cabos',
            'Teste de estabilidade',
            'Instalação do sistema',
            'Configuração completa'
        ]
    },
    'tela': {
        title: 'Troca de Tela Notebook',
        description: 'Substituição de tela danificada ou com defeito.',
        items: [
            'Diagnóstico do problema',
            'Troca de tela LCD/LED',
            'Troca de tela IPS',
            'Troca de tela touch',
            'Teste pós-reparo'
        ]
    },
    'bateria': {
        title: 'Troca de Bateria',
        description: 'Substituição de bateria de notebook.',
        items: [
            'Diagnóstico de bateria',
            'Troca de bateria',
            'Calibração da bateria',
            'Teste de autonomia'
        ]
    },
    'rede-wifi': {
        title: 'Configuração Wi-Fi',
        description: 'Instalação e configuração de redes sem fio.',
        items: [
            'Configuração de roteador',
            'Configuração de repetidor',
            'Rede mesh',
            'Segurança Wi-Fi',
            'Otimização de sinal'
        ]
    },
    'rede-cabo': {
        title: 'Rede Cabeada',
        description: 'Instalação de infraestrutura de rede com cabos.',
        items: [
            'Passagem de cabos',
            'Instalação de tomadas',
            'Configuração de switch',
            'Teste de conectividade',
            'Organização de cabos'
        ]
    },
    'compartilhamento': {
        title: 'Compartilhamento',
        description: 'Configuração de recursos compartilhados em rede.',
        items: [
            'Compartilhamento de pastas',
            'Compartilhamento de impressoras',
            'Configuração de NAS',
            'Permissões de acesso'
        ]
    },
    'suporte-remoto': {
        title: 'Suporte Remoto',
        description: 'Atendimento técnico via acesso remoto.',
        items: [
            'Acesso remoto seguro',
            'Resolução de problemas',
            'Configurações do sistema',
            'Instalação de programas',
            'Suporte rápido e eficiente'
        ]
    }
};

// Toggle mobile menu
function toggleMenu() {
    document.getElementById('nav').classList.toggle('active');
}

// Filter services
function filterServices(category) {
    const cards = document.querySelectorAll('.service-card');
    const buttons = document.querySelectorAll('.tab-btn');
    
    buttons.forEach(btn => btn.classList.remove('active'));
    event.target.classList.add('active');
    
    cards.forEach(card => {
        if (category === 'all' || card.dataset.category === category) {
            card.style.display = 'block';
        } else {
            card.style.display = 'none';
        }
    });
}

// Modal functions
function openModal(serviceId) {
    const modal = document.getElementById('serviceModal');
    const data = servicesData[serviceId];
    
    if (data) {
        document.getElementById('modalTitle').textContent = data.title;
        document.getElementById('modalDescription').textContent = data.description;
        
        const list = document.getElementById('modalList');
        list.innerHTML = data.items.map(item => `<li><i class="fas fa-check"></i> ${item}</li>`).join('');
    }
    
    modal.classList.add('active');
}

function closeModal() {
    document.getElementById('serviceModal').classList.remove('active');
}

// Close modal on outside click
document.getElementById('serviceModal').addEventListener('click', function(e) {
    if (e.target === this) {
        closeModal();
    }
});

// Send to WhatsApp
function sendToWhatsapp(e) {
    e.preventDefault();
    
    const name = document.getElementById('name').value;
    const phone = document.getElementById('phone').value;
    const service = document.getElementById('service').value;
    const message = document.getElementById('message').value;
    
    const text = `Olá, me chamo ${name}%0A%0ATelefone: ${phone}%0AServiço: ${service}%0A%0AMensagem: ${message}`;
    
    window.open(`https://wa.me/5532984871810?text=${text}`, '_blank');
}

// Scroll animations
const observerOptions = {
    threshold: 0.1
};

const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            entry.target.style.opacity = '1';
            entry.target.style.transform = 'translateY(0)';
        }
    });
}, observerOptions);

document.querySelectorAll('.service-card').forEach(card => {
    card.style.opacity = '0';
    card.style.transform = 'translateY(20px)';
    card.style.transition = 'all 0.5s';
    observer.observe(card);
});
