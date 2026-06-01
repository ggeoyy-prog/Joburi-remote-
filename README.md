# Joburi-remote-```react
import React, { useState, useMemo } from 'react';

// Date inițiale (Mock Data) în limba română
const INITIAL_JOBS = [
  {
    id: 'job-1',
    title: 'Senior React Developer',
    company: 'TechFlow România',
    logoBg: 'bg-indigo-600',
    category: 'IT & Software',
    type: 'Full-time',
    level: 'Senior (5+ ani)',
    salary: '3500 - 4800 EUR',
    location: 'Remote (România)',
    date: 'Astăzi',
    featured: true,
    description: 'Căutăm un coleg pasionat de React, arhitectură curată și bune practici în dezvoltarea de aplicații web de mari dimensiuni. Te vei alătura unei echipe dinamice și vei contribui la definirea viitoarei noastre platforme SaaS.',
    requirements: [
      'Peste 5 ani de experiență în JavaScript/TypeScript și React.',
      'Experiență solidă cu manageri de stare (Redux Toolkit, Zustand sau similare).',
      'Cunoștințe avansate de Tailwind CSS și design responsive.',
      'Abilitatea de a scrie teste unitare (Jest, React Testing Library).'
    ],
    benefits: [
      'Buget anual pentru echipamente și birou acasă (1000 EUR).',
      'Abonament medical privat premium.',
      'Zile de concediu suplimentare bazate pe vechime.',
      'Program de lucru complet flexibil.'
    ],
    applyEmail: 'cariere@techflow.ro'
  },
  {
    id: 'job-2',
    title: 'Specialist Marketing Digital',
    company: 'GrowMedia Agency',
    logoBg: 'bg-emerald-600',
    category: 'Marketing & PR',
    type: 'Full-time',
    level: 'Mid-level (2-5 ani)',
    salary: '1200 - 1800 EUR',
    location: 'Remote (România)',
    date: 'Ieri',
    featured: false,
    description: 'Ești creativ și iubești cifrele în același timp? Căutăm un specialist marketing digital care să coordoneze campaniile de Facebook Ads, Google Ads și să optimizeze rata de conversie pentru clienții noștri din e-commerce.',
    requirements: [
      'Minim 2 ani de experiență demonstrabilă în gestionarea campaniilor plătite.',
      'Cunoștințe bune de Google Analytics 4 (GA4) și Google Tag Manager.',
      'Abilități excelente de copywriting în limba română.',
      'Orientare spre rezultate și analiză de date.'
    ],
    benefits: [
      'Bonusuri lunare de performanță din profitul campaniilor.',
      'Acces gratuit la cursuri internaționale acreditate (Udemy, CXL).',
      'Team building-uri opționale la munte și la mare.',
      'Vineri scurtă (program până la ora 14:00).'
    ],
    applyEmail: 'jobs@growmedia.ro'
  },
  {
    id: 'job-3',
    title: 'UI/UX Designer',
    company: 'PixelPerfect',
    logoBg: 'bg-purple-600',
    category: 'Design & Creativ',
    type: 'Freelance / Proiect',
    level: 'Mid-level (2-5 ani)',
    salary: '40 - 60 EUR / oră',
    location: 'Remote',
    date: 'Acum 3 zile',
    featured: true,
    description: 'Avem nevoie de un designer talentat pentru un proiect de redesign complet al unei aplicații mobile de fintech. Colaborarea este pe bază de contract B2B, cu posibilitate de prelungire pe termen lung.',
    requirements: [
      'Portofoliu solid cu design-uri de aplicații web și mobile (Figma).',
      'Înțelegerea profundă a fluxurilor de utilizator și a prototipării interactive.',
      'Abilități excelente de comunicare și prezentare a soluțiilor de design.',
      'Experiența anterioară în domeniul Fintech constituie un avantaj.'
    ],
    benefits: [
      'Plată orară flexibilă și sigură.',
      'Colaborare directă cu fondatorii startup-ului.',
      'Flexibilitate totală a orelor de lucru.',
      'Toate resursele de design și licențele plătite de noi.'
    ],
    applyEmail: 'hello@pixelperfect.design'
  },
  {
    id: 'job-4',
    title: 'Suport Clienți (Limba Franceză)',
    company: 'EuroSupport SRL',
    logoBg: 'bg-pink-600',
    category: 'Suport Clienți',
    type: 'Part-time',
    level: 'Junior (0-2 ani)',
    salary: '800 - 1100 EUR',
    location: 'Remote (România)',
    date: 'Acum 4 zile',
    featured: false,
    description: 'Ești vorbitor nativ sau avansat de limba franceză și îți place să ajuți oamenii? Te invităm în echipa noastră de suport clienți, unde vei oferi asistență prin chat, e-mail și telefon pentru o platformă internațională de turism.',
    requirements: [
      'Limba franceză la nivel excelent (minim C1 scris și vorbit).',
      'Abilități foarte bune de comunicare și empatie.',
      'Bune abilități de utilizare a calculatorului (pachetul MS Office, Zendesk este un plus).',
      'Disponibilitate pentru lucrul în ture flexibile.'
    ],
    benefits: [
      'Cursuri intensive de formare profesională plătită.',
      'Asigurare medicală privată extinsă.',
      'Sistem de mentorat dedicat pentru o integrare ușoară.',
      'Mediu de lucru multicultural.'
    ],
    applyEmail: 'recrutare@eurosupport.ro'
  },
  {
    id: 'job-5',
    title: 'QA Automation Engineer',
    company: 'Fintech Solutions',
    logoBg: 'bg-blue-600',
    category: 'IT & Software',
    type: 'Full-time',
    level: 'Senior (5+ ani)',
    salary: '2800 - 4000 EUR',
    location: 'Remote (România)',
    date: 'Acum 5 zile',
    featured: false,
    description: 'Căutăm un QA Automation de elită care să asigure standardele de calitate pentru produsele noastre bancare. Te vei ocupa de scrierea scripturilor de testare automată, integrarea lor în pipeline-ul de CI/CD și monitorizarea performanțelor aplicațiilor.',
    requirements: [
      'Peste 4 ani de experiență în QA Automation (Selenium, Cypress sau Playwright).',
      'Cunoștințe bune de programare (Java, Python sau JavaScript).',
      'Experiență cu tool-uri de CI/CD (Jenkins, GitLab CI, GitHub Actions).',
      'Gândire analitică superioară și atenție la detalii.'
    ],
    benefits: [
      'Al 13-lea salariu garantat la final de an.',
      'Buget substanțial pentru dezvoltare personală și certificări.',
      'Echipament Apple de ultimă generație inclus.',
      'Abonament Bookster și servicii wellness premium.'
    ],
    applyEmail: 'hr@fintechsolutions.com'
  },
  {
    id: 'job-6',
    title: 'Copywriter & Content Writer',
    company: 'Editura Virtuală',
    logoBg: 'bg-amber-600',
    category: 'Scriere & Traduceri',
    type: 'Freelance / Proiect',
    level: 'Junior (0-2 ani)',
    salary: '600 - 900 EUR',
    location: 'Remote',
    date: 'Acum o săptămână',
    featured: false,
    description: 'Dacă iubești cuvintele și poți scrie texte captivante pe diverse teme, de la tehnologie la lifestyle, te vrem în echipa noastră de creatori de conținut. Vei redacta articole de blog optimizate SEO, postări social media și newslettere.',
    requirements: [
      'Portofoliu de articole publicate sau exemple de texte scrise anterior.',
      'Cunoștințe de bază privind regulile de redactare SEO.',
      'Ortografie și gramatică impecabilă în limba română.',
      'Capacitatea de a respecta termenele limită strânse.'
    ],
    benefits: [
      'Volum stabil de muncă lunar.',
      'Feedback constructiv de la editori cu experiență.',
      'Colaborare 100% flexibilă și de la distanță.',
      'Posibilitatea de a semna articolele cu propriul nume.'
    ],
    applyEmail: 'redactie@edituravirtuala.ro'
  }
];

const CATEGORIES = [
  'Toate',
  'IT & Software',
  'Marketing & PR',
  'Design & Creativ',
  'Suport Clienți',
  'Vânzări',
  'Scriere & Traduceri',
  'Management'
];

const JOB_TYPES = [
  'Toate',
  'Full-time',
  'Part-time',
  'Freelance / Proiect',
  'Stagiu / Internship'
];

const EXPERIENCES = [
  'Toate',
  'Junior (0-2 ani)',
  'Mid-level (2-5 ani)',
  'Senior (5+ ani)'
];

export default function App() {
  const [jobs, setJobs] = useState(INITIAL_JOBS);
  const [favorites, setFavorites] = useState([]);
  const [searchTerm, setSearchTerm] = useState('');
  const [selectedCategory, setSelectedCategory] = useState('Toate');
  const [selectedType, setSelectedType] = useState('Toate');
  const [selectedLevel, setSelectedLevel] = useState('Toate');
  
  // Navigație principală: 'explore' | 'post' | 'my-jobs' | 'favorites' | 'about'
  const [activeTab, setActiveTab] = useState('explore');
  
  // Job-ul curent selectat pentru detalii (modal sau ecran complet pe mobil)
  const [selectedJob, setSelectedJob] = useState(null);
  
  // Formular pentru job nou
  const [newJob, setNewJob] = useState({
    title: '',
    company: '',
    category: 'IT & Software',
    type: 'Full-time',
    level: 'Junior (0-2 ani)',
    salary: '',
    location: 'Remote (România)',
    description: '',
    requirementsString: '',
    benefitsString: '',
    applyEmail: ''
  });

  const [notification, setNotification] = useState(null);

  const showNotification = (message, type = 'success') => {
    setNotification({ message, type });
    setTimeout(() => {
      setNotification(null);
    }, 4000);
  };

  // Toggle Favorite
  const toggleFavorite = (id, e) => {
    e.stopPropagation();
    if (favorites.includes(id)) {
      setFavorites(favorites.filter(favId => favId !== id));
      showNotification('Anunț eliminat din favorite.', 'info');
    } else {
      setFavorites([...favorites, id]);
      showNotification('Anunț salvat la favorite!', 'success');
    }
  };

  // Logica de căutare și filtrare
  const filteredJobs = useMemo(() => {
    return jobs.filter(job => {
      const matchesSearch = 
        job.title.toLowerCase().includes(searchTerm.toLowerCase()) ||
        job.company.toLowerCase().includes(searchTerm.toLowerCase()) ||
        job.description.toLowerCase().includes(searchTerm.toLowerCase());
      
      const matchesCategory = selectedCategory === 'Toate' || job.category === selectedCategory;
      const matchesType = selectedType === 'Toate' || job.type === selectedType;
      const matchesLevel = selectedLevel === 'Toate' || job.level === selectedLevel;

      return matchesSearch && matchesCategory && matchesType && matchesLevel;
    });
  }, [jobs, searchTerm, selectedCategory, selectedType, selectedLevel]);

  // Joburile salvate la favorite
  const favoriteJobsList = useMemo(() => {
    return jobs.filter(job => favorites.includes(job.id));
  }, [jobs, favorites]);

  // Formular trimitere job nou
  const handleCreateJob = (e) => {
    e.preventDefault();
    if (!newJob.title || !newJob.company || !newJob.description || !newJob.applyEmail) {
      showNotification('Vă rugăm să completați toate câmpurile obligatorii!', 'error');
      return;
    }

    const createdJob = {
      id: `job-custom-${Date.now()}`,
      title: newJob.title,
      company: newJob.company,
      logoBg: 'bg-slate-700',
      category: newJob.category,
      type: newJob.type,
      level: newJob.level,
      salary: newJob.salary || 'Nespecificat',
      location: newJob.location,
      date: 'Astăzi',
      featured: false,
      description: newJob.description,
      requirements: newJob.requirementsString.split('\n').filter(r => r.trim() !== ''),
      benefits: newJob.benefitsString.split('\n').filter(b => b.trim() !== ''),
      applyEmail: newJob.applyEmail,
      isUserCreated: true
    };

    setJobs([createdJob, ...jobs]);
    showNotification('Felicitări! Anunțul dumneavoastră a fost publicat cu succes.', 'success');
    
    // Resetare formular și navigare înapoi la explorare
    setNewJob({
      title: '',
      company: '',
      category: 'IT & Software',
      type: 'Full-time',
      level: 'Junior (0-2 ani)',
      salary: '',
      location: 'Remote (România)',
      description: '',
      requirementsString: '',
      benefitsString: '',
      applyEmail: ''
    });
    setActiveTab('explore');
  };

  // Ștergere job creat de utilizator
  const handleDeleteJob = (id, e) => {
    e.stopPropagation();
    setJobs(jobs.filter(job => job.id !== id));
    setFavorites(favorites.filter(favId => favId !== id));
    if (selectedJob && selectedJob.id === id) {
      setSelectedJob(null);
    }
    showNotification('Anunțul a fost șters permanent.', 'success');
  };

  const userPostedJobs = useMemo(() => {
    return jobs.filter(job => job.isUserCreated);
  }, [jobs]);

  return (
    <div className="min-h-screen bg-slate-50 text-slate-800 font-sans flex flex-col selection:bg-indigo-200">
      
      {/* Alertă / Notificare */}
      {notification && (
        <div className="fixed top-4 right-4 z-50 flex items-center gap-2 px-4 py-3 rounded-xl shadow-lg transition-all duration-300 transform translate-y-0 text-white animate-bounce" style={{
          backgroundColor: notification.type === 'success' ? '#10B981' : notification.type === 'error' ? '#EF4444' : '#3B82F6'
        }}>
          <span>
            {notification.type === 'success' ? '✓' : notification.type === 'error' ? '⚠' : 'ℹ'}
          </span>
          <p className="font-medium text-sm">{notification.message}</p>
        </div>
      )}

      {/* Antet / Navigation Header */}
      <header className="bg-white border-b border-slate-200 sticky top-0 z-40">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div className="flex items-center justify-between h-16">
            
            {/* Logo */}
            <div className="flex items-center gap-2 cursor-pointer" onClick={() => { setActiveTab('explore'); setSelectedJob(null); }}>
              <div className="bg-indigo-600 text-white p-2 rounded-xl flex items-center justify-center shadow-md shadow-indigo-200">
                <svg className="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2.5" d="M21 13.255A23.931 23.931 0 0112 15c-3.183 0-6.22-.62-9-1.745M16 6V4a2 2 0 00-2-2h-4a2 2 0 00-2 2v2m4 6h.01M5 20h14a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
                </svg>
              </div>
              <div>
                <span className="text-xl font-extrabold tracking-tight bg-gradient-to-r from-indigo-600 to-indigo-800 bg-clip-text text-transparent">
                  Joburi Remote
                </span>
                <span className="text-xs block font-bold text-slate-500 tracking-wider uppercase -mt-1">România</span>
              </div>
            </div>

            {/* Meniu Desktop */}
            <nav className="hidden md:flex items-center gap-1">
              <button 
                onClick={() => { setActiveTab('explore'); setSelectedJob(null); }}
                className={`px-4 py-2 rounded-xl font-medium text-sm transition-all ${activeTab === 'explore' ? 'bg-indigo-50 text-indigo-700' : 'text-slate-600 hover:text-slate-900 hover:bg-slate-50'}`}
              >
                Caută Joburi
              </button>
              <button 
                onClick={() => { setActiveTab('favorites'); setSelectedJob(null); }}
                className={`px-4 py-2 rounded-xl font-medium text-sm transition-all flex items-center gap-1.5 ${activeTab === 'favorites' ? 'bg-indigo-50 text-indigo-700' : 'text-slate-600 hover:text-slate-900 hover:bg-slate-50'}`}
              >
                Salvated ({favorites.length})
              </button>
              <button 
                onClick={() => { setActiveTab('my-jobs'); setSelectedJob(null); }}
                className={`px-4 py-2 rounded-xl font-medium text-sm transition-all ${activeTab === 'my-jobs' ? 'bg-indigo-50 text-indigo-700' : 'text-slate-600 hover:text-slate-900 hover:bg-slate-50'}`}
              >
                Anunțurile Mele
              </button>
              <button 
                onClick={() => { setActiveTab('about'); setSelectedJob(null); }}
                className={`px-4 py-2 rounded-xl font-medium text-sm transition-all ${activeTab === 'about' ? 'bg-indigo-50 text-indigo-700' : 'text-slate-600 hover:text-slate-900 hover:bg-slate-50'}`}
              >
                Despre Noi
              </button>
            </nav>

            {/* CTA Desktop */}
            <div className="hidden md:block">
              <button 
                onClick={() => { setActiveTab('post'); setSelectedJob(null); }}
                className="bg-indigo-600 hover:bg-indigo-700 text-white font-semibold text-sm px-5 py-2.5 rounded-xl shadow-md shadow-indigo-100 hover:shadow-lg transition-all flex items-center gap-2 transform active:scale-95"
              >
                <svg className="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2.5" d="M12 4v16m8-8H4" />
                </svg>
                Postează Anunț Gratuit
              </button>
            </div>

            {/* Meniu Mobil - Vizibil doar pe ecrane mici */}
            <div className="flex md:hidden items-center gap-2">
              <button 
                onClick={() => { setActiveTab('favorites'); setSelectedJob(null); }}
                className="p-2 text-slate-500 hover:text-indigo-600 transition-colors relative"
              >
                <svg className="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z" />
                </svg>
                {favorites.length > 0 && (
                  <span className="absolute top-1 right-1 bg-indigo-600 text-white text-[10px] w-4 h-4 rounded-full flex items-center justify-center font-bold">
                    {favorites.length}
                  </span>
                )}
              </button>
              <button 
                onClick={() => { setActiveTab('post'); setSelectedJob(null); }}
                className="bg-indigo-600 text-white p-2 rounded-xl"
                title="Adaugă job"
              >
                <svg className="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2.5" d="M12 4v16m8-8H4" />
                </svg>
              </button>
            </div>

          </div>
        </div>
      </header>

      {/* Navigație mobilă de jos (Bottom Bar) */}
      <div className="md:hidden fixed bottom-0 left-0 right-0 bg-white border-t border-slate-200 py-2 px-4 flex justify-around items-center z-40 shadow-xl">
        <button 
          onClick={() => { setActiveTab('explore'); setSelectedJob(null); }}
          className={`flex flex-col items-center gap-1 text-[11px] font-medium ${activeTab === 'explore' ? 'text-indigo-600' : 'text-slate-500'}`}
        >
          <svg className="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
          </svg>
          Caută
        </button>
        <button 
          onClick={() => { setActiveTab('favorites'); setSelectedJob(null); }}
          className={`flex flex-col items-center gap-1 text-[11px] font-medium ${activeTab === 'favorites' ? 'text-indigo-600' : 'text-slate-500'}`}
        >
          <svg className="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z" />
          </svg>
          Salvate
        </button>
        <button 
          onClick={() => { setActiveTab('my-jobs'); setSelectedJob(null); }}
          className={`flex flex-col items-center gap-1 text-[11px] font-medium ${activeTab === 'my-jobs' ? 'text-indigo-600' : 'text-slate-500'}`}
        >
          <svg className="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z" />
          </svg>
          Anunțurile Mele
        </button>
        <button 
          onClick={() => { setActiveTab('about'); setSelectedJob(null); }}
          className={`flex flex-col items-center gap-1 text-[11px] font-medium ${activeTab === 'about' ? 'text-indigo-600' : 'text-slate-500'}`}
        >
          <svg className="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
          </svg>
          Despre
        </button>
      </div>

      {/* Main Content */}
      <main className="flex-grow pb-24 md:pb-12">
        
        {/* TAB 1: EXPLORARE & CĂUTARE JOBURI */}
        {activeTab === 'explore' && (
          <div>
            {/* Hero Section */}
            <section className="bg-gradient-to-br from-indigo-900 via-slate-900 to-indigo-950 text-white py-16 px-4 relative overflow-hidden">
              <div className="absolute inset-0 opacity-10 bg-[radial-gradient(#4f46e5_1px,transparent_1px)] [background-size:16px_16px]"></div>
              
              <div className="max-w-4xl mx-auto text-center relative z-10">
                <span className="bg-indigo-500/20 text-indigo-300 border border-indigo-500/30 font-semibold text-xs tracking-wider uppercase px-4 py-1.5 rounded-full inline-block mb-4">
                  🚀 Lucru de oriunde din România
                </span>
                <h1 className="text-3xl sm:text-5xl font-extrabold tracking-tight mb-4 leading-tight">
                  Găsește jobul remote ideal. <br />
                  <span className="bg-gradient-to-r from-indigo-300 via-cyan-200 to-white bg-clip-text text-transparent">
                    Fără navetă, doar rezultate.
                  </span>
                </h1>
                <p className="text-slate-300 text-base sm:text-lg max-w-2xl mx-auto mb-8">
                  Descoperă listări actualizate zilnic de la companii din România și din străinătate care oferă flexibilitate totală și beneficii atractive.
                </p>

                {/* Zona de Căutare */}
                <div className="bg-white p-2 rounded-2xl shadow-xl max-w-3xl mx-auto flex flex-col md:flex-row gap-2">
                  <div className="flex-1 flex items-center gap-2 px-3 py-2 text-slate-800">
                    <svg className="w-5 h-5 text-slate-400 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
                    </svg>
                    <input 
                      type="text" 
                      placeholder="Caută după titlu, companie, cuvinte cheie..."
                      value={searchTerm}
                      onChange={(e) => setSearchTerm(e.target.value)}
                      className="w-full bg-transparent focus:outline-none text-slate-800 text-sm placeholder:text-slate-400"
                    />
                    {searchTerm && (
                      <button 
                        onClick={() => setSearchTerm('')}
                        className="text-xs font-semibold bg-slate-100 hover:bg-slate-200 text-slate-600 px-2.5 py-1 rounded-lg"
                      >
                        Șterge
                      </button>
                    )}
                  </div>
                  
                  <div className="border-t md:border-t-0 md:border-l border-slate-100 md:h-10 my-auto"></div>

                  <div className="flex items-center gap-2 px-3 py-2 text-slate-500 shrink-0">
                    <svg className="w-5 h-5 text-slate-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                      <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
                    </svg>
                    <span className="text-sm font-semibold text-slate-700">Remote / Acasă</span>
                  </div>

                  <button className="bg-indigo-600 hover:bg-indigo-700 text-white font-bold text-sm px-6 py-3 rounded-xl transition-colors active:scale-95">
                    Caută Acum
                  </button>
                </div>

                {/* Statistici rapide */}
                <div className="flex flex-wrap items-center justify-center gap-6 mt-10 text-slate-400 text-xs sm:text-sm">
                  <div className="flex items-center gap-2">
                    <span className="text-white font-bold text-base">{jobs.length}</span> Joburi remote disponibile
                  </div>
                  <div className="w-1.5 h-1.5 rounded-full bg-indigo-500 hidden sm:block"></div>
                  <div className="flex items-center gap-2">
                    <span className="text-white font-bold text-base">Sute de</span> Aplicări lunare
                  </div>
                  <div className="w-1.5 h-1.5 rounded-full bg-indigo-500 hidden sm:block"></div>
                  <div className="flex items-center gap-2">
                    <span className="text-white font-bold text-base">100%</span> Verificate manual
                  </div>
                </div>
              </div>
            </section>

            {/* Secțiune Filtre & Listări */}
            <section className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
              
              {/* Filtre Bar */}
              <div className="bg-white p-4 rounded-2xl border border-slate-200 shadow-sm mb-8">
                <div className="flex items-center gap-2 mb-4">
                  <svg className="w-5 h-5 text-indigo-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M12 6V4m0 2a2 2 0 100 4m0-4a2 2 0 110 4m-6 8a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4m6 6v10m6-2a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4" />
                  </svg>
                  <h3 className="font-bold text-slate-800">Filtrează anunțurile</h3>
                </div>

                <div className="grid grid-cols-1 sm:grid-cols-3 gap-4">
                  {/* Categorie */}
                  <div>
                    <label className="block text-xs font-bold text-slate-500 uppercase tracking-wider mb-1.5">Domeniu</label>
                    <select 
                      value={selectedCategory} 
                      onChange={(e) => setSelectedCategory(e.target.value)}
                      className="w-full bg-slate-50 border border-slate-200 text-slate-700 text-sm rounded-xl px-3 py-2.5 focus:bg-white focus:outline-none focus:ring-2 focus:ring-indigo-100 transition-all"
                    >
                      {CATEGORIES.map(cat => <option key={cat} value={cat}>{cat}</option>)}
                    </select>
                  </div>

                  {/* Tip contract */}
                  <div>
                    <label className="block text-xs font-bold text-slate-500 uppercase tracking-wider mb-1.5">Tip Job</label>
                    <select 
                      value={selectedType} 
                      onChange={(e) => setSelectedType(e.target.value)}
                      className="w-full bg-slate-50 border border-slate-200 text-slate-700 text-sm rounded-xl px-3 py-2.5 focus:bg-white focus:outline-none focus:ring-2 focus:ring-indigo-100 transition-all"
                    >
                      {JOB_TYPES.map(type => <option key={type} value={type}>{type}</option>)}
                    </select>
                  </div>

                  {/* Nivel Experiență */}
                  <div>
                    <label className="block text-xs font-bold text-slate-500 uppercase tracking-wider mb-1.5">Experiență</label>
                    <select 
                      value={selectedLevel} 
                      onChange={(e) => setSelectedLevel(e.target.value)}
                      className="w-full bg-slate-50 border border-slate-200 text-slate-700 text-sm rounded-xl px-3 py-2.5 focus:bg-white focus:outline-none focus:ring-2 focus:ring-indigo-100 transition-all"
                    >
                      {EXPERIENCES.map(exp => <option key={exp} value={exp}>{exp}</option>)}
                    </select>
                  </div>
                </div>

                {/* Resetare filtre active */}
                {(selectedCategory !== 'Toate' || selectedType !== 'Toate' || selectedLevel !== 'Toate' || searchTerm !== '') && (
                  <div className="flex items-center justify-between border-t border-slate-100 mt-4 pt-3">
                    <span className="text-xs text-slate-500">
                      Filtre active detectate. Au fost găsite <strong className="text-slate-800">{filteredJobs.length}</strong> joburi.
                    </span>
                    <button 
                      onClick={() => {
                        setSelectedCategory('Toate');
                        setSelectedType('Toate');
                        setSelectedLevel('Toate');
                        setSearchTerm('');
                      }}
                      className="text-xs font-bold text-indigo-600 hover:text-indigo-800 flex items-center gap-1 bg-indigo-50 hover:bg-indigo-100/70 px-3 py-1.5 rounded-lg transition-all"
                    >
                      Resetează filtrele
                    </button>
                  </div>
                )}
              </div>

              {/* Lista Principală de Joburi */}
              <div className="grid grid-cols-1 lg:grid-cols-3 gap-8">
                
                {/* Partea stângă/mijloc: Gridul de Joburi */}
                <div className="lg:col-span-2 space-y-4">
                  <div className="flex items-center justify-between mb-2">
                    <h2 className="text-lg font-extrabold text-slate-800 flex items-center gap-2">
                      <span>Anunțuri Recente</span>
                      <span className="bg-slate-200 text-slate-700 text-xs px-2.5 py-0.5 rounded-full font-bold">
                        {filteredJobs.length}
                      </span>
                    </h2>
                  </div>

                  {filteredJobs.length === 0 ? (
                    <div className="bg-white rounded-2xl border border-slate-200 p-8 text-center">
                      <div className="w-16 h-16 bg-slate-100 rounded-full flex items-center justify-center mx-auto mb-4">
                        <svg className="w-8 h-8 text-slate-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                          <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M9.172 16.172a4 4 0 015.656 0M9 10h.01M15 10h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
                        </svg>
                      </div>
                      <h3 className="font-bold text-slate-800 text-lg mb-1">Niciun rezultat găsit</h3>
                      <p className="text-slate-500 text-sm max-w-sm mx-auto mb-6">
                        Nu am găsit anunțuri de joburi care să corespundă criteriilor alese. Încearcă să modifici filtrele sau să ștergi căutarea.
                      </p>
                      <button 
                        onClick={() => {
                          setSelectedCategory('Toate');
                          setSelectedType('Toate');
                          setSelectedLevel('Toate');
                          setSearchTerm('');
                        }}
                        className="bg-indigo-600 hover:bg-indigo-700 text-white font-semibold text-sm px-5 py-2.5 rounded-xl transition-colors"
                      >
                        Resetează toate căutările
                      </button>
                    </div>
                  ) : (
                    filteredJobs.map((job) => {
                      const isFavorite = favorites.includes(job.id);
                      return (
                        <div 
                          key={job.id}
                          onClick={() => setSelectedJob(job)}
                          className={`bg-white rounded-2xl border transition-all p-5 flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 cursor-pointer relative group ${
                            job.featured 
                              ? 'border-indigo-200 shadow-md shadow-indigo-50/50 hover:shadow-lg' 
                              : 'border-slate-200 hover:border-slate-300 hover:shadow-md'
                          }`}
                        >
                          {job.featured && (
                            <span className="absolute -top-2.5 left-5 bg-gradient-to-r from-amber-500 to-orange-500 text-white text-[10px] font-bold tracking-wider uppercase px-2.5 py-0.5 rounded-full shadow-sm">
                              Recomandat
                            </span>
                          )}

                          <div className="flex gap-4 items-start">
                            {/* Logo înlocuitor cu inițiale */}
                            <div className={`${job.logoBg} text-white w-12 h-12 rounded-xl flex items-center justify-center font-bold text-base shrink-0 shadow-sm`}>
                              {job.company.substring(0, 2).toUpperCase()}
                            </div>
                            
                            <div>
                              <div className="flex flex-wrap items-center gap-2 mb-1">
                                <span className="text-xs font-semibold text-slate-500">{job.company}</span>
                                <span className="text-slate-300 text-xs">•</span>
                                <span className="text-xs text-slate-400">{job.date}</span>
                              </div>
                              <h3 className="font-extrabold text-slate-800 text-base sm:text-lg group-hover:text-indigo-600 transition-colors">
                                {job.title}
                              </h3>
                              
                              {/* Tag-uri/Informații cheie */}
                              <div className="flex flex-wrap gap-2 mt-2.5">
                                <span className="bg-indigo-50 text-indigo-700 text-[11px] font-bold px-2.5 py-1 rounded-lg">
                                  {job.category}
                                </span>
                                <span className="bg-slate-100 text-slate-600 text-[11px] font-medium px-2.5 py-1 rounded-lg">
                                  {job.type}
                                </span>
                                <span className="bg-slate-100 text-slate-600 text-[11px] font-medium px-2.5 py-1 rounded-lg">
                                  {job.level}
                                </span>
                              </div>
                            </div>
                          </div>

                          {/* Partea Dreaptă: Salariu și Acțiune */}
                          <div className="flex sm:flex-col items-end justify-between w-full sm:w-auto border-t sm:border-t-0 pt-3 sm:pt-0 border-slate-100 mt-1 sm:mt-0">
                            <div className="text-left sm:text-right">
                              <span className="text-xs text-slate-400 block font-semibold">Estimare Salariu</span>
                              <span className="text-sm font-extrabold text-slate-800 bg-emerald-50 text-emerald-800 px-2 py-0.5 rounded-md inline-block mt-0.5">
                                {job.salary}
                              </span>
                            </div>

                            <div className="flex items-center gap-2 mt-2">
                              {/* Buton favorite */}
                              <button 
                                onClick={(e) => toggleFavorite(job.id, e)}
                                className={`p-2 rounded-xl transition-all ${
                                  isFavorite 
                                    ? 'bg-rose-50 text-rose-600 border border-rose-100' 
                                    : 'bg-slate-50 hover:bg-slate-100 text-slate-400 hover:text-slate-600 border border-transparent'
                                }`}
                                title={isFavorite ? "Elimină de la favorite" : "Salvează la favorite"}
                              >
                                <svg className="w-5 h-5 fill-current" viewBox="0 0 24 24">
                                  <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z" />
                                </svg>
                              </button>

                              {/* Buton detalii */}
                              <button className="bg-slate-900 hover:bg-slate-800 text-white font-bold text-xs px-4 py-2.5 rounded-xl transition-colors hidden sm:block">
                                Detalii Job
                              </button>
                            </div>
                          </div>

                        </div>
                      );
                    })
                  )}
                </div>

                {/* Partea dreaptă: Sidebar Widget */}
                <div className="space-y-6">
                  
                  {/* Widget: De ce lucrul de acasă? */}
                  <div className="bg-gradient-to-br from-indigo-600 to-indigo-800 text-white p-6 rounded-2xl shadow-md relative overflow-hidden">
                    <div className="absolute right-0 bottom-0 opacity-10 translate-y-6 translate-x-4">
                      <svg className="w-32 h-32" fill="currentColor" viewBox="0 0 24 24">
                        <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm1 15h-2v-6h2v6zm0-8h-2V7h2v2z" />
                      </svg>
                    </div>
                    <h3 className="font-extrabold text-lg mb-2">Comunitatea Remote RO</h3>
                    <p className="text-indigo-100 text-xs leading-relaxed mb-4">
                      România devine rapid un hub global pentru munca la distanță. Beneficiezi de viteză internet de top, flexibilitate legislativă și costuri de trai eficiente.
                    </p>
                    <ul className="space-y-2 text-xs text-indigo-50 font-semibold">
                      <li className="flex items-center gap-1.5">
                        <span className="text-emerald-400">✓</span> Flexibilitate deplină
                      </li>
                      <li className="flex items-center gap-1.5">
                        <span className="text-emerald-400">✓</span> Salarii competitive de tip West-EU/US
                      </li>
                      <li className="flex items-center gap-1.5">
                        <span className="text-emerald-400">✓</span> Echilibru excelent viață-muncă
                      </li>
                    </ul>
                  </div>

                  {/* Widget: Companii Partenere în România */}
                  <div className="bg-white p-6 rounded-2xl border border-slate-200 shadow-sm">
                    <h3 className="font-extrabold text-slate-800 text-sm uppercase tracking-wider mb-4">Recomandări din Ghid</h3>
                    <div className="space-y-4">
                      <div className="p-3 bg-slate-50 rounded-xl hover:bg-slate-100/50 transition-colors cursor-pointer">
                        <span className="text-[10px] uppercase font-bold text-indigo-600 block">Articol Util</span>
                        <h4 className="font-bold text-slate-800 text-xs mt-0.5">Cum să negociezi un salariu în regim remote B2B</h4>
                        <p className="text-slate-500 text-[11px] mt-1 line-clamp-2">Află pașii esențiali pentru deschiderea unui SRL sau PFA și taxarea muncii remote în 2026.</p>
                      </div>

                      <div className="p-3 bg-slate-50 rounded-xl hover:bg-slate-100/50 transition-colors cursor-pointer">
                        <span className="text-[10px] uppercase font-bold text-emerald-600 block">Noutate Legislativă</span>
                        <h4 className="font-bold text-slate-800 text-xs mt-0.5">Telemunca în Codul Muncii românesc</h4>
                        <p className="text-slate-500 text-[11px] mt-1 line-clamp-2">Ce obligații au angajatorii români legat de sănătatea în muncă și echipamente.</p>
                      </div>
                    </div>
                  </div>

                  {/* Widget: Abonează-te la Newsletter */}
                  <div className="bg-slate-900 text-white p-6 rounded-2xl shadow-sm">
                    <h3 className="font-extrabold text-base mb-2">Alertă de Joburi</h3>
                    <p className="text-slate-400 text-xs leading-relaxed mb-4">
                      Primește cele mai noi oportunități remote direct pe e-mailul tău în fiecare zi de luni.
                    </p>
                    <form onSubmit={(e) => { e.preventDefault(); showNotification('Te-ai abonat cu succes!', 'success'); }} className="space-y-2">
                      <input 
                        type="email" 
                        required
                        placeholder="Adresa ta de e-mail"
                        className="w-full bg-slate-800 text-white border border-slate-700 text-xs px-3 py-2.5 rounded-xl placeholder:text-slate-500 focus:outline-none focus:border-indigo-500"
                      />
                      <button 
                        type="submit"
                        className="w-full bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-bold py-2.5 rounded-xl transition-colors"
                      >
                        Abonează-te Gratuit
                      </button>
                    </form>
                  </div>

                </div>

              </div>
            </section>
          </div>
        )}

        {/* TAB 2: ADAUGĂ UN JOB NOU */}
        {activeTab === 'post' && (
          <section className="max-w-3xl mx-auto px-4 sm:px-6 py-12">
            <div className="bg-white rounded-3xl border border-slate-200 shadow-xl overflow-hidden">
              
              {/* Form Header */}
              <div className="bg-gradient-to-r from-indigo-600 to-indigo-800 text-white px-8 py-8 text-center sm:text-left">
                <span className="bg-indigo-500/30 text-indigo-100 text-xs font-bold tracking-wider uppercase px-3 py-1 rounded-full">
                  Fără Costuri ascunse
                </span>
                <h1 className="text-2xl sm:text-3xl font-extrabold tracking-tight mt-2">Publică un job gratuit</h1>
                <p className="text-indigo-100 text-sm mt-1">
                  Ajută-ne să punem în legătură profesioniștii de excepție cu angajatorii ideali. Completează formularul de mai jos.
                </p>
              </div>

              {/* Form Body */}
              <form onSubmit={handleCreateJob} className="p-6 sm:p-8 space-y-6">
                
                {/* Informații Generale */}
                <div>
                  <h3 className="text-sm font-bold text-indigo-600 uppercase tracking-wider mb-4 pb-1 border-b border-slate-100">
                    1. Detalii Companie & Job
                  </h3>
                  
                  <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                      <label className="block text-xs font-bold text-slate-600 mb-1">
                        Nume Companie <span className="text-rose-500">*</span>
                      </label>
                      <input 
                        type="text"
                        required
                        placeholder="Ex: TechInnovate SRL"
                        value={newJob.company}
                        onChange={(e) => setNewJob({...newJob, company: e.target.value})}
                        className="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-2.5 text-sm focus:bg-white focus:outline-none focus:ring-2 focus:ring-indigo-100"
                      />
                    </div>

                    <div>
                      <label className="block text-xs font-bold text-slate-600 mb-1">
                        Titlu Job <span className="text-rose-500">*</span>
                      </label>
                      <input 
                        type="text"
                        required
                        placeholder="Ex: Customer Success Representative"
                        value={newJob.title}
                        onChange={(e) => setNewJob({...newJob, title: e.target.value})}
                        className="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-2.5 text-sm focus:bg-white focus:outline-none focus:ring-2 focus:ring-indigo-100"
                      />
                    </div>
                  </div>
                </div>

                {/* Categorii și Clasificare */}
                <div className="grid grid-cols-1 sm:grid-cols-3 gap-4">
                  <div>
                    <label className="block text-xs font-bold text-slate-600 mb-1">Domeniu / Categorie</label>
                    <select 
                      value={newJob.category}
                      onChange={(e) => setNewJob({...newJob, category: e.target.value})}
                      className="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2.5 text-sm focus:bg-white focus:outline-none focus:ring-2 focus:ring-indigo-100"
                    >
                      {CATEGORIES.filter(cat => cat !== 'Toate').map(cat => (
                        <option key={cat} value={cat}>{cat}</option>
                      ))}
                    </select>
                  </div>

                  <div>
                    <label className="block text-xs font-bold text-slate-600 mb-1">Tip Job</label>
                    <select 
                      value={newJob.type}
                      onChange={(e) => setNewJob({...newJob, type: e.target.value})}
                      className="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2.5 text-sm focus:bg-white focus:outline-none focus:ring-2 focus:ring-indigo-100"
                    >
                      {JOB_TYPES.filter(t => t !== 'Toate').map(type => (
                        <option key={type} value={type}>{type}</option>
                      ))}
                    </select>
                  </div>

                  <div>
                    <label className="block text-xs font-bold text-slate-600 mb-1">Experiență solicitată</label>
                    <select 
                      value={newJob.level}
                      onChange={(e) => setNewJob({...newJob, level: e.target.value})}
                      className="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2.5 text-sm focus:bg-white focus:outline-none focus:ring-2 focus:ring-indigo-100"
                    >
                      {EXPERIENCES.filter(e => e !== 'Toate').map(exp => (
                        <option key={exp} value={exp}>{exp}</option>
                      ))}
                    </select>
                  </div>
                </div>

                {/* Salariul și Locația */}
                <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div>
                    <label className="block text-xs font-bold text-slate-600 mb-1">
                      Salariu estimat (Recomandat)
                    </label>
                    <input 
                      type="text"
                      placeholder="Ex: 1500 - 2000 EUR / Lună"
                      value={newJob.salary}
                      onChange={(e) => setNewJob({...newJob, salary: e.target.value})}
                      className="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-2.5 text-sm focus:bg-white focus:outline-none focus:ring-2 focus:ring-indigo-100"
                    />
                  </div>

                  <div>
                    <label className="block text-xs font-bold text-slate-600 mb-1">
                      Restricție Locație (Dacă există)
                    </label>
                    <input 
                      type="text"
                      placeholder="Ex: Remote (Doar România) sau Global"
                      value={newJob.location}
                      onChange={(e) => setNewJob({...newJob, location: e.target.value})}
                      className="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-2.5 text-sm focus:bg-white focus:outline-none focus:ring-2 focus:ring-indigo-100"
                    />
                  </div>
                </div>

                {/* Detalii Conținut */}
                <div>
                  <h3 className="text-sm font-bold text-indigo-600 uppercase tracking-wider mb-4 pb-1 border-b border-slate-100">
                    2. Descriere, Cerințe & Beneficii
                  </h3>

                  <div className="space-y-4">
                    <div>
                      <label className="block text-xs font-bold text-slate-600 mb-1">
                        Descriere Job <span className="text-rose-500">*</span>
                      </label>
                      <textarea 
                        required
                        rows="4"
                        placeholder="Descrieți pe scurt rolul, echipa și principalele responsabilități..."
                        value={newJob.description}
                        onChange={(e) => setNewJob({...newJob, description: e.target.value})}
                        className="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-2.5 text-sm focus:bg-white focus:outline-none focus:ring-2 focus:ring-indigo-100"
                      ></textarea>
                    </div>

                    <div>
                      <label className="block text-xs font-bold text-slate-600 mb-1">
                        Cerințe cheie (Una pe linie)
                      </label>
                      <textarea 
                        rows="3"
                        placeholder="Ex: Excelentă cunoaștere a limbii engleze.&#10;Minim 1 an de experiență similară."
                        value={newJob.requirementsString}
                        onChange={(e) => setNewJob({...newJob, requirementsString: e.target.value})}
                        className="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-2.5 text-sm focus:bg-white focus:outline-none focus:ring-2 focus:ring-indigo-100"
                      ></textarea>
                    </div>

                    <div>
                      <label className="block text-xs font-bold text-slate-600 mb-1">
                        Beneficii oferite (Una pe linie)
                      </label>
                      <textarea 
                        rows="3"
                        placeholder="Ex: Program 100% de acasă.&#10;Abonament medical privat."
                        value={newJob.benefitsString}
                        onChange={(e) => setNewJob({...newJob, benefitsString: e.target.value})}
                        className="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-2.5 text-sm focus:bg-white focus:outline-none focus:ring-2 focus:ring-indigo-100"
                      ></textarea>
                    </div>
                  </div>
                </div>

                {/* Contact de Aplicare */}
                <div>
                  <h3 className="text-sm font-bold text-indigo-600 uppercase tracking-wider mb-4 pb-1 border-b border-slate-100">
                    3. Cum se aplică
                  </h3>

                  <div>
                    <label className="block text-xs font-bold text-slate-600 mb-1">
                      Adresă de e-mail sau link-ul paginii de cariere pentru aplicări <span className="text-rose-500">*</span>
                    </label>
                    <input 
                      type="text"
                      required
                      placeholder="Ex: recrutare@companie.ro sau https://companie.ro/cariere"
                      value={newJob.applyEmail}
                      onChange={(e) => setNewJob({...newJob, applyEmail: e.target.value})}
                      className="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-2.5 text-sm focus:bg-white focus:outline-none focus:ring-2 focus:ring-indigo-100"
                    />
                  </div>
                </div>

                {/* Butoane Acțiune */}
                <div className="flex flex-col sm:flex-row justify-end gap-3 pt-4 border-t border-slate-100">
                  <button 
                    type="button"
                    onClick={() => setActiveTab('explore')}
                    className="px-5 py-2.5 text-slate-600 hover:bg-slate-100 rounded-xl text-sm font-semibold transition-colors"
                  >
                    Anulează
                  </button>
                  <button 
                    type="submit"
                    className="bg-indigo-600 hover:bg-indigo-700 text-white font-bold text-sm px-6 py-2.5 rounded-xl transition-all shadow-md active:scale-95"
                  >
                    Publică Anunțul Acum
                  </button>
                </div>

              </form>
            </div>
          </section>
        )}

        {/* TAB 3: ANUNȚURILE MELE (GESTIONARE) */}
        {activeTab === 'my-jobs' && (
          <section className="max-w-4xl mx-auto px-4 sm:px-6 py-12">
            <div className="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 mb-8">
              <div>
                <h1 className="text-2xl sm:text-3xl font-extrabold text-slate-800">Joburile postate de tine</h1>
                <p className="text-slate-500 text-sm mt-1">Gestionează anunțurile pe care le-ai adăugat în această sesiune pe platformă.</p>
              </div>
              <button 
                onClick={() => setActiveTab('post')}
                className="bg-indigo-600 hover:bg-indigo-700 text-white font-bold text-sm px-4 py-2.5 rounded-xl transition-all flex items-center gap-2"
              >
                <svg className="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2.5" d="M12 4v16m8-8H4" />
                </svg>
                Postează încă un job
              </button>
            </div>

            {userPostedJobs.length === 0 ? (
              <div className="bg-white border border-slate-200 rounded-2xl p-10 text-center">
                <div className="w-16 h-16 bg-slate-100 rounded-full flex items-center justify-center mx-auto mb-4">
                  <svg className="w-8 h-8 text-slate-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-3 7h3m-3 4h3m-6-4h.01M9 16h.01" />
                  </svg>
                </div>
                <h3 className="font-bold text-slate-800 text-lg mb-1">Nu ai adăugat niciun job încă</h3>
                <p className="text-slate-500 text-sm max-w-sm mx-auto mb-6">
                  Anunțurile adăugate prin formularul nostru simplu vor apărea aici pentru a le putea monitoriza sau șterge.
                </p>
                <button 
                  onClick={() => setActiveTab('post')}
                  className="bg-indigo-50 hover:bg-indigo-100 text-indigo-700 font-bold text-sm px-5 py-2.5 rounded-xl transition-colors"
                >
                  Adaugă primul tău anunț
                </button>
              </div>
            ) : (
              <div className="space-y-4">
                {userPostedJobs.map(job => (
                  <div key={job.id} className="bg-white border border-slate-200 rounded-2xl p-5 flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4">
                    <div>
                      <div className="flex items-center gap-2 mb-1">
                        <span className="text-xs font-bold text-indigo-600">{job.category}</span>
                        <span className="text-slate-300">•</span>
                        <span className="text-xs text-slate-400">{job.type}</span>
                      </div>
                      <h3 className="font-bold text-slate-800 text-lg">{job.title}</h3>
                      <p className="text-slate-500 text-xs mt-0.5">Companie: <strong>{job.company}</strong> | Salariu: <strong className="text-emerald-700">{job.salary}</strong></p>
                    </div>

                    <div className="flex items-center gap-2 w-full sm:w-auto border-t sm:border-t-0 pt-3 sm:pt-0 border-slate-100">
                      <button 
                        onClick={() => setSelectedJob(job)}
                        className="flex-1 sm:flex-none text-slate-700 hover:text-slate-900 bg-slate-100 hover:bg-slate-200 px-4 py-2 rounded-xl text-xs font-bold transition-all"
                      >
                        Vizualizează
                      </button>
                      <button 
                        onClick={(e) => handleDeleteJob(job.id, e)}
                        className="flex-1 sm:flex-none text-rose-600 hover:text-rose-700 bg-rose-50 hover:bg-rose-100/70 px-4 py-2 rounded-xl text-xs font-bold transition-all"
                      >
                        Șterge Anunț
                      </button>
                    </div>
                  </div>
                ))}
              </div>
            )}
          </section>
        )}

        {/* TAB 4: JOBURI FAVORITE */}
        {activeTab === 'favorites' && (
          <section className="max-w-4xl mx-auto px-4 sm:px-6 py-12">
            <div className="mb-8">
              <h1 className="text-2xl sm:text-3xl font-extrabold text-slate-800">Joburi Salvate</h1>
              <p className="text-slate-500 text-sm mt-1">Vizualizează și gestionează oportunitățile pe care le-ai adăugat în lista ta de preferințe.</p>
            </div>

            {favoriteJobsList.length === 0 ? (
              <div className="bg-white border border-slate-200 rounded-2xl p-10 text-center">
                <div className="w-16 h-16 bg-rose-50 text-rose-500 rounded-full flex items-center justify-center mx-auto mb-4">
                  <svg className="w-8 h-8 fill-current" viewBox="0 0 24 24">
                    <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z" />
                  </svg>
                </div>
                <h3 className="font-bold text-slate-800 text-lg mb-1">Nu ai niciun job salvat</h3>
                <p className="text-slate-500 text-sm max-w-sm mx-auto mb-6">
                  Ori de câte ori găsești un job interesant, dă click pe iconița de inimioară pentru a-l memora aici.
                </p>
                <button 
                  onClick={() => setActiveTab('explore')}
                  className="bg-indigo-600 hover:bg-indigo-700 text-white font-bold text-sm px-5 py-2.5 rounded-xl transition-colors"
                >
                  Explorează joburile acum
                </button>
              </div>
            ) : (
              <div className="space-y-4">
                {favoriteJobsList.map(job => (
                  <div 
                    key={job.id} 
                    onClick={() => setSelectedJob(job)}
                    className="bg-white border border-slate-200 hover:border-slate-300 rounded-2xl p-5 flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 cursor-pointer transition-all"
                  >
                    <div className="flex gap-4">
                      <div className={`${job.logoBg} text-white w-12 h-12 rounded-xl flex items-center justify-center font-bold text-base shrink-0`}>
                        {job.company.substring(0, 2).toUpperCase()}
                      </div>
                      <div>
                        <span className="text-xs font-semibold text-slate-500 block mb-0.5">{job.company}</span>
                        <h3 className="font-extrabold text-slate-800 text-base sm:text-lg">{job.title}</h3>
                        <div className="flex flex-wrap gap-2 mt-2">
                          <span className="bg-slate-100 text-slate-600 text-[10px] font-bold px-2 py-0.5 rounded-md">{job.category}</span>
                          <span className="bg-slate-100 text-slate-600 text-[10px] font-medium px-2 py-0.5 rounded-md">{job.type}</span>
                          <span className="bg-emerald-50 text-emerald-800 text-[10px] font-bold px-2 py-0.5 rounded-md">{job.salary}</span>
                        </div>
                      </div>
                    </div>

                    <div className="flex items-center gap-2 w-full sm:w-auto border-t sm:border-t-0 pt-3 sm:pt-0 border-slate-100 justify-end">
                      <button 
                        onClick={(e) => toggleFavorite(job.id, e)}
                        className="text-rose-600 bg-rose-50 hover:bg-rose-100 p-2.5 rounded-xl transition-all"
                        title="Elimină"
                      >
                        <svg className="w-5 h-5 fill-current" viewBox="0 0 24 24">
                          <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z" />
                        </svg>
                      </button>
                      <button className="bg-slate-900 hover:bg-slate-800 text-white font-bold text-xs px-4 py-2.5 rounded-xl transition-all">
                        Detalii
                      </button>
                    </div>
                  </div>
                ))}
              </div>
            )}
          </section>
        )}

        {/* TAB 5: DESPRE NOI / DESPRE PLATFORMĂ */}
        {activeTab === 'about' && (
          <section className="max-w-3xl mx-auto px-4 sm:px-6 py-12">
            <div className="bg-white rounded-3xl border border-slate-200 p-8 sm:p-10 shadow-sm space-y-6">
              <div className="text-center">
                <span className="text-indigo-600 font-extrabold tracking-wider uppercase text-xs">Misiunea Noastră</span>
                <h1 className="text-3xl font-black text-slate-800 mt-1">Despre „Joburi Remote România”</h1>
                <p className="text-slate-500 text-sm mt-2 max-w-lg mx-auto">
                  Suntem cea mai modernă comunitate dedicată exclusiv listării oportunităților de muncă la distanță pentru specialiștii români.
                </p>
              </div>

              <hr className="border-slate-100" />

              <div className="space-y-4 text-slate-600 text-sm leading-relaxed">
                <h2 className="font-extrabold text-slate-800 text-lg">De ce am creat această platformă?</h2>
                <p>
                  Lumea muncii s-a schimbat ireversibil. Credem cu tărie că potențialul profesional nu ar trebui limitat de geografie sau de timpul petrecut în trafic pe marile bulevarde. „Joburi Remote România” conectează gratuit talentele din orice colț al țării (sau români stabiliți în diaspora) cu branduri naționale și internaționale de excepție.
                </p>
                
                <h2 className="font-extrabold text-slate-800 text-lg pt-2">Cum funcționează?</h2>
                <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div className="p-4 bg-slate-50 rounded-2xl">
                    <h3 className="font-bold text-indigo-700 text-sm mb-1">Pentru Candidați</h3>
                    <p className="text-xs text-slate-500">Cauți complet gratuit, filtrezi după competențe, pachet salarial și aplici direct pe e-mailul angajatorului, fără conturi complexe sau bătăi de cap.</p>
                  </div>
                  <div className="p-4 bg-slate-50 rounded-2xl">
                    <h3 className="font-bold text-indigo-700 text-sm mb-1">Pentru Companii</h3>
                    <p className="text-xs text-slate-500">Adaugi anunțul de angajare în mai puțin de 3 minute. Candidații care doresc flexibilitate și autonomie vor aplica direct la tine.</p>
                  </div>
                </div>

                <div className="bg-indigo-50 border-l-4 border-indigo-500 p-4 rounded-r-xl mt-6">
                  <h4 className="font-bold text-indigo-800 text-sm mb-1">Vrei să colaborăm?</h4>
                  <p className="text-xs text-indigo-700 leading-relaxed">
                    Suntem deschiși la propuneri de parteneriate, integrări cu agenții de HR, sau sponsorizări pe site. Ne poți trimite oricând un mesaj la <strong>partener@joburiremote.ro</strong>.
                  </p>
                </div>
              </div>
            </div>
          </section>
        )}

      </main>

      {/* MODAL DETALII JOB (Apare la click pe un job) */}
      {selectedJob && (
        <div className="fixed inset-0 z-50 overflow-y-auto flex items-center justify-center p-4 bg-slate-900/60 backdrop-blur-sm animate-fade-in">
          
          <div className="bg-white rounded-3xl w-full max-w-3xl shadow-2xl overflow-hidden max-h-[90vh] flex flex-col">
            
            {/* Modal Header */}
            <div className="bg-slate-900 text-white p-6 sm:p-8 shrink-0 relative">
              <button 
                onClick={() => setSelectedJob(null)}
                className="absolute top-4 right-4 text-slate-400 hover:text-white bg-slate-800/80 hover:bg-slate-800 p-2 rounded-xl transition-all"
                title="Închide"
              >
                <svg className="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2.5" d="M6 18L18 6M6 6l12 12" />
                </svg>
              </button>

              <div className="flex gap-4 items-center">
                <div className={`${selectedJob.logoBg} text-white w-14 h-14 rounded-2xl flex items-center justify-center font-bold text-xl shadow-md`}>
                  {selectedJob.company.substring(0,2).toUpperCase()}
                </div>
                <div>
                  <div className="flex items-center gap-2 mb-1">
                    <span className="text-xs font-bold text-indigo-400">{selectedJob.company}</span>
                    <span className="text-slate-500">•</span>
                    <span className="text-xs text-slate-300">{selectedJob.location}</span>
                  </div>
                  <h2 className="text-xl sm:text-2xl font-black leading-tight pr-8">{selectedJob.title}</h2>
                </div>
              </div>

              {/* Tag-uri sub antet */}
              <div className="flex flex-wrap gap-2 mt-4">
                <span className="bg-slate-800 text-slate-200 text-xs font-semibold px-3 py-1 rounded-lg">
                  💼 {selectedJob.category}
                </span>
                <span className="bg-slate-800 text-slate-200 text-xs font-semibold px-3 py-1 rounded-lg">
                  ⏱ {selectedJob.type}
                </span>
                <span className="bg-slate-800 text-slate-200 text-xs font-semibold px-3 py-1 rounded-lg">
                  🎓 {selectedJob.level}
                </span>
              </div>
            </div>

            {/* Modal Body (Scrollable) */}
            <div className="p-6 sm:p-8 overflow-y-auto space-y-6">
              
              {/* Salariu Section */}
              <div className="bg-emerald-50 rounded-2xl p-4 flex justify-between items-center border border-emerald-100">
                <div>
                  <span className="text-xs font-bold text-emerald-800 uppercase tracking-wider block">Buget Salarial estimat</span>
                  <span className="text-lg font-black text-emerald-900">{selectedJob.salary}</span>
                </div>
                <div className="bg-emerald-100 text-emerald-800 px-3 py-1 rounded-full text-xs font-bold">
                  B2B sau CIM
                </div>
              </div>

              {/* Descriere */}
              <div className="space-y-2">
                <h3 className="font-extrabold text-slate-800 text-base">Descrierea Rolului:</h3>
                <p className="text-slate-600 text-sm leading-relaxed whitespace-pre-line">{selectedJob.description}</p>
              </div>

              {/* Cerinte (daca exista) */}
              {selectedJob.requirements && selectedJob.requirements.length > 0 && (
                <div className="space-y-2">
                  <h3 className="font-extrabold text-slate-800 text-base">Cerințe fundamentale:</h3>
                  <ul className="space-y-2">
                    {selectedJob.requirements.map((req, idx) => (
                      <li key={idx} className="flex gap-2.5 text-sm text-slate-600 items-start">
                        <span className="text-indigo-600 font-extrabold shrink-0">•</span>
                        <span>{req}</span>
                      </li>
                    ))}
                  </ul>
                </div>
              )}

              {/* Beneficii (daca exista) */}
              {selectedJob.benefits && selectedJob.benefits.length > 0 && (
                <div className="space-y-2">
                  <h3 className="font-extrabold text-slate-800 text-base">Ce îți oferim în schimb:</h3>
                  <ul className="space-y-2">
                    {selectedJob.benefits.map((ben, idx) => (
                      <li key={idx} className="flex gap-2.5 text-sm text-slate-600 items-start">
                        <span className="text-emerald-600 font-bold shrink-0">✓</span>
                        <span>{ben}</span>
                      </li>
                    ))}
                  </ul>
                </div>
              )}

              {/* Atentionare */}
              <div className="bg-slate-50 rounded-2xl p-4 text-xs text-slate-500 leading-relaxed border border-slate-100">
                ⚠️ <strong>Atenție!</strong> Joburi Remote România nu intermediază plățile și nu percepe comisioane. Recomandăm să citiți întotdeauna cu atenție condițiile contractuale înainte de a semna un parteneriat.
              </div>

            </div>

            {/* Modal Footer (CTA pentru aplicare) */}
            <div className="bg-slate-50 px-6 py-5 shrink-0 border-t border-slate-100 flex flex-col sm:flex-row gap-3 justify-between items-center">
              
              <div className="text-center sm:text-left">
                <span className="text-xs text-slate-400 block font-semibold">Publicat recent</span>
                <span className="text-xs text-slate-600 font-bold">Contact direct angajator</span>
              </div>

              <div className="flex gap-2 w-full sm:w-auto">
                <button 
                  onClick={(e) => { toggleFavorite(selectedJob.id, e); }}
                  className={`px-4 py-2.5 rounded-xl border font-bold text-sm transition-all flex items-center justify-center gap-1.5 ${
                    favorites.includes(selectedJob.id)
                      ? 'bg-rose-50 text-rose-600 border-rose-200'
                      : 'bg-white hover:bg-slate-100 text-slate-700 border-slate-200'
                  }`}
                >
                  <svg className="w-5 h-5 fill-current" viewBox="0 0 24 24">
                    <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z" />
                  </svg>
                  {favorites.includes(selectedJob.id) ? 'Salvat' : 'Salvează'}
                </button>
                
                <a 
                  href={selectedJob.applyEmail.startsWith('http') ? selectedJob.applyEmail : `mailto:${selectedJob.applyEmail}?subject=Aplicare: ${selectedJob.title}`}
                  target="_blank" 
                  rel="noopener noreferrer"
                  className="bg-indigo-600 hover:bg-indigo-700 text-white font-extrabold text-sm px-6 py-2.5 rounded-xl text-center flex-grow sm:flex-grow-0 shadow-md shadow-indigo-100 transition-colors"
                >
                  Aplică Acum 🚀
                </a>
              </div>

            </div>

          </div>
        </div>
      )}

      {/* Footer modern în limba română */}
      <footer className="bg-slate-900 text-slate-400 py-12 mt-auto border-t border-slate-800">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div className="grid grid-cols-1 md:grid-cols-4 gap-8">
            
            {/* Informatii Brand */}
            <div className="space-y-3">
              <div className="flex items-center gap-2">
                <div className="bg-indigo-600 text-white p-1.5 rounded-lg flex items-center justify-center">
                  <svg className="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2.5" d="M21 13.255A23.931 23.931 0 0112 15c-3.183 0-6.22-.62-9-1.745M16 6V4a2 2 0 00-2-2h-4a2 2 0 00-2 2v2m4 6h.01M5 20h14a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
                  </svg>
                </div>
                <span className="font-extrabold text-white text-lg">Joburi Remote</span>
              </div>
              <p className="text-xs leading-relaxed">
                Cea mai îndrăgită platformă din România dedicată exclusiv stilului de viață remote și locurilor de muncă flexibile.
              </p>
              <div className="pt-2 text-xs text-slate-500">
                © 2026 Joburi Remote România. Toate drepturile rezervate.
              </div>
            </div>

            {/* Categorii populare */}
            <div>
              <h4 className="font-bold text-white text-sm mb-4">Domenii De Top</h4>
              <ul className="space-y-2 text-xs">
                <li>
                  <button onClick={() => { setSelectedCategory('IT & Software'); setActiveTab('explore'); }} className="hover:text-white transition-colors text-left">
                    IT & Programare Remote
                  </button>
                </li>
                <li>
                  <button onClick={() => { setSelectedCategory('Marketing & PR'); setActiveTab('explore'); }} className="hover:text-white transition-colors text-left">
                    Marketing Digital & SEO
                  </button>
                </li>
                <li>
                  <button onClick={() => { setSelectedCategory('Design & Creativ'); setActiveTab('explore'); }} className="hover:text-white transition-colors text-left">
                    Design & Ilustrație Figma
                  </button>
                </li>
                <li>
                  <button onClick={() => { setSelectedCategory('Suport Clienți'); setActiveTab('explore'); }} className="hover:text-white transition-colors text-left">
                    Relații Clienți & Call Center
                  </button>
                </li>
              </ul>
            </div>

            {/* Link-uri Utile */}
            <div>
              <h4 className="font-bold text-white text-sm mb-4">Navigație Rapidă</h4>
              <ul className="space-y-2 text-xs">
                <li>
                  <button onClick={() => setActiveTab('explore')} className="hover:text-white transition-colors text-left">
                    Explorează Anunțuri
                  </button>
                </li>
                <li>
                  <button onClick={() => setActiveTab('favorites')} className="hover:text-white transition-colors text-left">
                    Joburi Favorite
                  </button>
                </li>
                <li>
                  <button onClick={() => setActiveTab('post')} className="hover:text-white transition-colors text-left">
                    Adaugă Job Gratuit
                  </button>
                </li>
                <li>
                  <button onClick={() => setActiveTab('about')} className="hover:text-white transition-colors text-left">
                    Ghid Telemuncă
                  </button>
                </li>
              </ul>
            </div>

            {/* Legal / Social */}
            <div>
              <h4 className="font-bold text-white text-sm mb-4">Informații Legale</h4>
              <ul className="space-y-2 text-xs">
                <li className="hover:text-white cursor-pointer transition-colors">Termeni și Condiții</li>
                <li className="hover:text-white cursor-pointer transition-colors">Politica de Confidențialitate (GDPR)</li>
                <li className="hover:text-white cursor-pointer transition-colors">Politica de Cookie-uri</li>
                <li className="hover:text-white cursor-pointer transition-colors">ANPC</li>
              </ul>
            </div>

          </div>
        </div>
      </footer>

    </div>
  );
}

```
