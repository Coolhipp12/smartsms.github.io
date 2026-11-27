import React, { useState, useEffect, useMemo, useRef } from 'react';
import {
  LayoutDashboard,
  ScanSearch,
  Users,
  FolderUp,
  Megaphone,
  Send,
  Layers,
  MessageSquareShare,
  Smartphone,
  History,
  FileText,
  Settings,
  DatabaseBackup,
  HelpCircle,
  Globe,
  Sun,
  Moon,
  CheckCircle2,
  AlertTriangle,
  XCircle,
  Plus,
  Trash2,
  Edit3,
  Download,
  Upload,
  Search,
  Play,
  Pause,
  Square,
  RotateCcw,
  ShieldCheck,
  QrCode,
  Wifi,
  Usb,
  RefreshCw,
  Copy,
  Check,
  Sparkles,
  FileSpreadsheet,
  ChevronRight,
  Lock,
  UserMinus,
  Terminal,
  Info,
} from 'lucide-react';

/**
 * SMART SMS MANAGER — Application de bureau web complète (FR / EN)
 * Conforme au cahier des charges technique et fonctionnel.
 * Persistance automatique via localStorage avec gestion d'erreurs.
 */

const STORAGE_KEY = 'smart_sms_manager_state_v1';

const DEFAULT_GROUPS = [
  'Famille',
  'Amis',
  'Collègues',
  'Personnel',
  'Associations',
  "Membres d'une communauté",
  'Clients',
  'Partenaires',
];

// Préfixes indicatifs opérateurs Côte d'Ivoire (+225 / 10 chiffres)
const IVORY_COAST_OPERATORS = [
  { name: 'Orange CI', prefixes: ['07', '05', '01'], rateXof: 25 },
  { name: 'MTN CI', prefixes: ['05', '04', '02'], rateXof: 25 },
  { name: 'Moov Africa CI', prefixes: ['01', '05', '07'], rateXof: 20 },
];

// Normalisation et validation téléphonique internationale / Côte d'Ivoire (+225)
function normalizeAndValidatePhone(rawInput, defaultCountry = 'CI', defaultDialCode = '+225') {
  if (!rawInput || typeof rawInput !== 'string') {
    return { normalized: '', country: defaultCountry, operator: 'Inconnu', status: 'Invalide', reason: 'Vide' };
  }
  let cleaned = rawInput.replace(/[^\d+]/g, '');
  if (cleaned.startsWith('00')) {
    cleaned = '+' + cleaned.slice(2);
  }

  let normalized = cleaned;
  let country = defaultCountry;
  let operator = 'À identifier';
  let status = 'À vérifier';
  let reason = 'Format à vérifier';

  // Cas 00225 ou +225 (10 chiffres nationaux en CI)
  if (cleaned.startsWith('+225')) {
    const rest = cleaned.slice(4);
    normalized = '+225' + rest;
    country = 'CI';
    if (/^\d{10}$/.test(rest)) {
      const p2 = rest.slice(0, 2);
      // Attribution opérateur prioritaire sur les 2 premiers chiffres
      if (p2 === '07') operator = 'Orange CI';
      else if (p2 === '05') operator = 'MTN CI / Orange CI';
      else if (p2 === '04') operator = 'MTN CI';
      else if (p2 === '01') operator = 'Moov Africa CI / Orange CI';
      else if (p2 === '02') operator = 'MTN CI';
      else operator = 'Opérateur CI';

      if (['07', '05', '01', '04', '02'].includes(p2)) {
        status = 'Valide';
        reason = 'Format +225 à 10 chiffres valide';
      } else {
        status = 'À vérifier';
        reason = 'Préfixe national CI inhabituel';
      }
    } else if (/^\d{8}$/.test(rest)) {
      status = 'À vérifier';
      reason = 'Ancien format 8 chiffres CI (vérifier passage 10 chiffres)';
      operator = 'Ancien format CI';
    } else {
      status = 'Invalide';
      reason = 'Longueur +225 incorrecte';
    }
  } else if (/^\d{10}$/.test(cleaned) && defaultCountry === 'CI') {
    // Format national 10 chiffres CI -> normalisé en +225
    normalized = '+225' + cleaned;
    country = 'CI';
    const p2 = cleaned.slice(0, 2);
    if (p2 === '07') operator = 'Orange CI';
    else if (p2 === '05') operator = 'MTN CI / Orange CI';
    else if (p2 === '04') operator = 'MTN CI';
    else if (p2 === '01') operator = 'Moov Africa CI / Orange CI';
    else if (p2 === '02') operator = 'MTN CI';
    else operator = 'Opérateur CI';

    if (['07', '05', '01', '04', '02'].includes(p2)) {
      status = 'Valide';
      reason = 'Normalisé +225 (10 chiffres)';
    } else {
      status = 'À vérifier';
      reason = 'Préfixe à confirmer';
    }
  } else if (cleaned.startsWith('+') && /^\+\d{8,15}$/.test(cleaned)) {
    const code = cleaned.slice(1, 4);
    if (code === '221') {
      country = 'SN';
      operator = 'Orange/Free/Expresso SN';
      status = 'Valide';
      reason = 'Numéro international SN';
    } else if (code === '223') {
      country = 'ML';
      operator = 'Orange/Malitel ML';
      status = 'Valide';
      reason = 'Numéro international ML';
    } else if (code === '226') {
      country = 'BF';
      operator = 'Orange/Onatel/Telecel BF';
      status = 'Valide';
      reason = 'Numéro international BF';
    } else if (cleaned.startsWith('+33') && cleaned.length === 12) {
      country = 'FR';
      operator = 'Opérateur FR';
      status = 'Valide';
      reason = 'Numéro international FR';
    } else if (cleaned.startsWith('+1') && cleaned.length === 12) {
      country = 'US/CA';
      operator = 'Opérateur US/CA';
      status = 'Valide';
      reason = 'Numéro international NANP';
    } else {
      country = 'INTL';
      operator = 'International';
      status = 'À vérifier';
      reason = 'Indicatif international détecté';
    }
  } else {
    status = 'Invalide';
    reason = 'Format non reconnu';
  }

  return { normalized, country, operator, status, reason };
}

// Extraction intelligente de numéros depuis un texte brut (espaces, tirets, parenthèses, multi-lignes)
function extractNumbersFromText(text, sourceName = 'Texte collé', locationLabel = 'Section 1') {
  if (!text) return [];
  // Reconstitution prudente des numéros coupés sur 2 lignes avec tiret/retour ligne
  const joinedLines = text.replace(/(\+?\d[\d\s\-().]{5,})\s*\n\s*(\d[\d\s\-().]{2,})/g, '$1 $2');
  const candidateRegex = /(?:\+?\d{1,3}[\s.-]?)?(?:\(?\d{2,4}\)?[\s.-]?){2,5}\d{1,4}/g;
  const matches = joinedLines.match(candidateRegex) || [];

  const results = [];
  matches.forEach((raw, idx) => {
    const digitsOnly = raw.replace(/\D/g, '');
    if (digitsOnly.length < 7 || digitsOnly.length > 16) return;
    const info = normalizeAndValidatePhone(raw, 'CI', '+225');
    results.push({
      id: `${sourceName}-${locationLabel}-${idx}-${digitsOnly}-${Math.random().toString(36).slice(2, 6)}`,
      raw,
      phone: info.normalized || raw.trim(),
      country: info.country,
      operator: info.operator,
      status: info.status,
      reason: info.reason,
      sourceFile: sourceName,
      location: locationLabel,
      selected: info.status !== 'Invalide',
    });
  });
  return results;
}

// Calcul de segments SMS (GSM-7 vs Unicode/Emoji)
function analyzeSmsSegments(text) {
  const str = text || '';
  const length = str.length;
  // Détection simplifiée des caractères non-GSM7 (emojis, accents étendus hors GSM7 de base)
  const gsm7Basic = /^[@£$¥èéùìòÇ\nØø\rÅåΔ_ΦΓΛΩΠΨΣΘΞÆæßÉ !"#¤%&'()*+,\-./:;<=>?¡ABCDEFGHIJKLMNOPQRSTUVWXYZÄÖÑÜ§¿abcdefghijklmnopqrstuvwxyzäöñüà^{}\\[~\]|\€]*$/;
  const isUnicode = !gsm7Basic.test(str);
  if (length === 0) {
    return { chars: 0, segments: 0, encoding: 'GSM-7', limitPerSegment: 160 };
  }
  if (!isUnicode) {
    const segments = length <= 160 ? 1 : Math.ceil(length / 153);
    return { chars: length, segments, encoding: 'GSM-7', limitPerSegment: length <= 160 ? 160 : 153 };
  } else {
    const segments = length <= 70 ? 1 : Math.ceil(length / 67);
    return { chars: length, segments, encoding: 'Unicode (UTF-16)', limitPerSegment: length <= 70 ? 70 : 67 };
  }
}

// Application des variables de personnalisation
function applyVariables(template, contact = {}, groupName = 'Général') {
  const now = new Date();
  const dateStr = now.toLocaleDateString('fr-FR');
  const timeStr = now.toLocaleTimeString('fr-FR', { hour: '2-digit', minute: '2-digit' });
  const fullName = contact.name || 'Destinataire';
  const parts = fullName.trim().split(/\s+/);
  const firstName = contact.firstName || parts[0] || 'Client';
  const lastName = contact.lastName || parts.slice(1).join(' ') || '';

  return (template || '')
    .replace(/\{NOM\}/gi, lastName || fullName)
    .replace(/\{PRENOM\}/gi, firstName)
    .replace(/\{NUMERO\}/gi, contact.phone || '')
    .replace(/\{DATE\}/gi, dateStr)
    .replace(/\{HEURE\}/gi, timeStr)
    .replace(/\{GROUPE\}/gi, contact.group || groupName);
}

const INITIAL_CONTACTS = [
  {
    id: 'c-primary-1',
    name: 'Kouassi Konan (Ligne Principale 1)',
    firstName: 'Konan',
    lastName: 'Kouassi',
    phone: '+2250747005119',
    country: 'CI',
    operator: 'Orange CI',
    group: 'Personnel',
    source: 'Configuration Principale',
    addedAt: '2026-11-01 08:30',
    validationStatus: 'Valide',
    consent: 'Autorisé',
    notes: 'Numéro principal #1 configuré pour les tests et campagnes SMS.',
  },
  {
    id: 'c-primary-2',
    name: 'Diabaté Aminata (Ligne Principale 2)',
    firstName: 'Aminata',
    lastName: 'Diabaté',
    phone: '+2250142675058',
    country: 'CI',
    operator: 'Moov Africa CI / Orange CI',
    group: 'Clients',
    source: 'Configuration Principale',
    addedAt: '2026-11-01 08:35',
    validationStatus: 'Valide',
    consent: 'Autorisé',
    notes: 'Numéro principal #2 configuré pour les tests et campagnes SMS.',
  },
  {
    id: 'c-3',
    name: 'Touré Ibrahim',
    firstName: 'Ibrahim',
    lastName: 'Touré',
    phone: '+2250505112233',
    country: 'CI',
    operator: 'MTN CI / Orange CI',
    group: 'Collègues',
    source: 'Import Excel',
    addedAt: '2026-11-12 10:15',
    validationStatus: 'Valide',
    consent: 'Autorisé',
    notes: 'Responsable logistique région Nord.',
  },
  {
    id: 'c-4',
    name: 'Bamba Salimata',
    firstName: 'Salimata',
    lastName: 'Bamba',
    phone: '+2250708991122',
    country: 'CI',
    operator: 'Orange CI',
    group: 'Partenaires',
    source: 'Extraction PDF',
    addedAt: '2026-11-18 14:40',
    validationStatus: 'Valide',
    consent: 'Autorisé',
    notes: 'Partenaire distribution.',
  },
];

const INITIAL_TEMPLATES = [
  {
    id: 'tpl-1',
    title: 'Confirmation de rendez-vous',
    category: 'Clients',
    body: 'Bonjour {PRENOM}, nous confirmons votre rendez-vous du {DATE} à {HEURE}. Cordialement, Smart SMS Manager.',
  },
  {
    id: 'tpl-2',
    title: 'Rappel réunion équipe',
    category: 'Personnel',
    body: 'Salut {PRENOM} ({GROUPE}), réunion prévue le {DATE} à {HEURE}. Merci de confirmer sur {NUMERO}.',
  },
  {
    id: 'tpl-3',
    title: 'Notification promotionnelle (Consentement requis)',
    category: 'Clients',
    body: 'Bonjour {PRENOM}, découvrez nos nouveautés cette semaine. STOP pour vous désinscrire.',
  },
];

const INITIAL_HISTORY = [
  {
    id: 'log-101',
    timestamp: '2026-11-26 16:20:05',
    campaignName: 'Envoi individuel rapide',
    recipient: '+2250747005119',
    recipientName: 'Kouassi Konan (Ligne Principale 1)',
    simUsed: 'SIM 1 (Orange CI)',
    channel: 'Android SMS Direct',
    message: 'Bonjour Konan, test de connexion Smart SMS Manager opérationnel.',
    segments: 1,
    estimatedCost: 25,
    status: 'Confirmé livré',
    detail: 'Accepté par téléphone -> Transmis au réseau -> Accusé réception réseau confirmé',
  },
  {
    id: 'log-102',
    timestamp: '2026-11-26 16:22:18',
    campaignName: 'Envoi individuel rapide',
    recipient: '+2250142675058',
    recipientName: 'Diabaté Aminata (Ligne Principale 2)',
    simUsed: 'SIM 2 (Moov Africa CI)',
    channel: 'Android SMS Direct',
    message: 'Bonjour Aminata, vérification de réception SMS sur la ligne secondaire.',
    segments: 1,
    estimatedCost: 20,
    status: 'Transmis au réseau',
    detail: 'Accepté par téléphone -> Transmis au réseau (accusé de livraison final non encore reçu)',
  },
];

const INITIAL_STATE = {
  lang: 'fr',
  theme: 'light',
  contacts: INITIAL_CONTACTS,
  groups: DEFAULT_GROUPS,
  extractedItems: [],
  extractionStats: {
    extractedCount: 0,
    duplicatesMerged: 0,
  },
  importQueue: [],
  templates: INITIAL_TEMPLATES,
  history: INITIAL_HISTORY,
  optOutList: ['+2250799000000'],
  auditLog: [
    { id: 'aud-1', time: '2026-11-27 08:00', actor: 'Système', action: 'Initialisation base locale sécurisée et chargement des numéros principaux (+2250747005119, +2250142675058).' },
  ],
  simConfig: {
    selectedMode: 'SIM 1', // 'SIM 1' | 'SIM 2' | 'SIM par défaut' | 'Demander confirmation avant chaque campagne'
    confirmBeforeCampaign: true,
    sims: [
      {
        slot: 'SIM 1',
        operator: 'Orange CI',
        number: '+2250747005119',
        status: 'Active',
        smsAvailable: true,
        type: 'Nano-SIM physique',
        rateXof: 25,
      },
      {
        slot: 'SIM 2',
        operator: 'Moov Africa CI',
        number: '+2250142675058',
        status: 'Active',
        smsAvailable: true,
        type: 'Nano-SIM / eSIM',
        rateXof: 20,
      },
    ],
  },
  connections: {
    androidConnected: true,
    androidMethod: 'USB + Wi-Fi Local (Authentifié)',
    deviceName: 'Samsung Galaxy A54 (Android 14)',
    batteryLevel: '88%',
    googleMessagesConnected: false,
    googleMessagesPairedAt: null,
  },
  settings: {
    defaultCountry: 'CI',
    dialCode: '+225',
    numberFormat: 'E.164 (+225XXXXXXXXXX)',
    storageDir: 'C:\\Users\\Public\\Documents\\SmartSMSManager\\Data',
    backupDir: 'C:\\Users\\Public\\Documents\\SmartSMSManager\\Backups',
    sendingMethod: 'Android Companion SMS',
    campaignIntervalSec: 3,
    autoSave: true,
    notifications: true,
    passwordProtected: false,
  },
};

export default function App() {
  const [state, setState] = useState(() => {
    try {
      const saved = localStorage.getItem(STORAGE_KEY);
      if (saved) {
        const parsed = JSON.parse(saved);
        return {
          ...INITIAL_STATE,
          ...parsed,
          simConfig: { ...INITIAL_STATE.simConfig, ...(parsed.simConfig || {}) },
          connections: { ...INITIAL_STATE.connections, ...(parsed.connections || {}) },
          settings: { ...INITIAL_STATE.settings, ...(parsed.settings || {}) },
        };
      }
    } catch (err) {
      console.error('Erreur lecture localStorage:', err);
    }
    return INITIAL_STATE;
  });

  const [activeNav, setActiveNav] = useState('dashboard');
  const [toast, setToast] = useState(null);

  // États locaux pour l'extraction (Module 2)
  const [rawExtractText, setRawExtractText] = useState(
    `Liste contacts terrain :\n- Kouassi : +225 07 47 00 51 19\n- Diabaté : 01-42-67-50-58\n- Bureau (multi-ligne) : +225 05\n  05 11 22 33\n- International : +221 77 123 45 67\n- Doublon : +2250747005119\n- Invalide : 12345`
  );
  const [extractFilter, setExtractFilter] = useState('Tous');
  const [editingExtractedId, setEditingExtractedId] = useState(null);
  const [editingExtractedValue, setEditingExtractedValue] = useState('');
  const [targetGroupForExtracted, setTargetGroupForExtracted] = useState('Clients');

  // États locaux pour les contacts (Module 4)
  const [contactSearch, setContactSearch] = useState('');
  const [contactGroupFilter, setContactGroupFilter] = useState('Tous');
  const [contactOperatorFilter, setContactOperatorFilter] = useState('Tous');
  const [contactSortAsc, setContactSortAsc] = useState(true);
  const [newContact, setNewContact] = useState({
    name: '',
    phone: '+2250747005119',
    country: 'CI',
    operator: 'Orange CI',
    group: 'Clients',
    consent: 'Autorisé',
    notes: '',
  });
  const [newGroupName, setNewGroupName] = useState('');

  // États locaux pour l'importation de fichiers (Module 3)
  const [isProcessingQueue, setIsProcessingQueue] = useState(false);
  const [isPausedQueue, setIsPausedQueue] = useState(false);
  const queueTimerRef = useRef(null);
  const fileInputRef = useRef(null);

  // États locaux pour l'envoi individuel (Module 7)
  const [singleRecipientPhone, setSingleRecipientPhone] = useState('+2250747005119');
  const [singleRecipientName, setSingleRecipientName] = useState('Kouassi Konan');
  const [singleSimChoice, setSingleSimChoice] = useState('SIM 1');
  const [singleMessage, setSingleMessage] = useState(
    'Bonjour {PRENOM}, ceci est un message envoyé depuis Smart SMS Manager.'
  );
  const [confirmSingleModal, setConfirmSingleModal] = useState(false);

  // États locaux pour la campagne et l'envoi groupé (Modules 5 & 8)
  const [campaignName, setCampaignName] = useState('Campagne Information Novembre');
  const [campaignGroup, setCampaignGroup] = useState('Tous');
  const [onlyConsented, setOnlyConsented] = useState(true);
  const [excludedPhonesText, setExcludedPhonesText] = useState('');
  const [campaignMessage, setCampaignMessage] = useState(
    'Bonjour {PRENOM}, rappel important prévu le {DATE} à {HEURE} pour le groupe {GROUPE}.'
  );
  const [campaignSimChoice, setCampaignSimChoice] = useState('SIM 1');
  const [simulationReport, setSimulationReport] = useState(null);
  const [campaignQueue, setCampaignQueue] = useState([]);
  const [campaignRunning, setCampaignRunning] = useState(false);
  const campaignTimerRef = useRef(null);

  // États locaux pour modèles (Module 11)
  const [newTemplate, setNewTemplate] = useState({
    title: '',
    category: 'Clients',
    body: 'Bonjour {PRENOM}, merci pour votre confiance ({DATE}).',
  });

  // États locaux pour l'historique (Module 10)
  const [historyStatusFilter, setHistoryStatusFilter] = useState('Tous');
  const [historySearch, setHistorySearch] = useState('');

  // États locaux pour sauvegarde / suppression (Module 13)
  const [backupJsonInput, setBackupJsonInput] = useState('');
  const [newOptOutPhone, setNewOptOutPhone] = useState('');
  const [confirmWipeText, setConfirmWipeText] = useState('');

  // Persistance automatique dans localStorage
  useEffect(() => {
    try {
      if (state.settings?.autoSave !== false) {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      }
    } catch (err) {
      console.error('Erreur sauvegarde localStorage:', err);
    }
  }, [state]);

  const notify = (message, type = 'success') => {
    setToast({ id: Date.now(), message, type });
    setTimeout(() => {
      setToast((prev) => (prev && Date.now() - prev.id >= 3400 ? null : prev));
    }, 3500);
  };

  const addAudit = (action) => {
    setState((prev) => ({
      ...prev,
      auditLog: [
        {
          id: `aud-${Date.now()}-${Math.random().toString(36).slice(2, 5)}`,
          time: new Date().toLocaleString('fr-FR'),
          actor: 'Utilisateur',
          action,
        },
        ...(prev.auditLog || []).slice(0, 99),
      ],
    }));
  };

  const t = (fr, en) => (state.lang === 'en' ? en : fr);

  // KPIs calculés pour le Tableau de bord (Module 1)
  const kpis = useMemo(() => {
    const totalContacts = state.contacts.length;
    const extractedTotal = state.extractedItems.length + (state.extractionStats?.extractedCount || 0);
    const validExtracted = state.extractedItems.filter((i) => i.status === 'Valide').length;
    const seen = new Set();
    let duplicatesDetected = state.extractionStats?.duplicatesMerged || 0;
    for (const item of state.extractedItems) {
      if (seen.has(item.phone)) duplicatesDetected += 1;
      else seen.add(item.phone);
    }

    const sentCount = state.history.filter((h) =>
      ['Confirmé livré', 'Transmis au réseau', 'Accepté par le téléphone'].includes(h.status)
    ).length;
    const pendingCount = campaignQueue.filter((q) => q.status === 'En attente').length;
    const failedCount = state.history.filter((h) => h.status === 'Échec').length;

    return {
      totalContacts,
      extractedTotal,
      validExtracted,
      duplicatesDetected,
      sentCount,
      pendingCount,
      failedCount,
    };
  }, [state.contacts, state.extractedItems, state.extractionStats, state.history, campaignQueue]);

  const navItems = [
    { id: 'dashboard', label: t('1. Tableau de bord', '1. Dashboard'), icon: LayoutDashboard },
    { id: 'extract', label: t('2. Extraction de numéros', '2. Number Extraction'), icon: ScanSearch },
    { id: 'contacts', label: t('3. Gestion des contacts', '3. Contacts'), icon: Users },
    { id: 'import', label: t('4. Importation des fichiers', '4. File Import'), icon: FolderUp },
    { id: 'campaign-builder', label: t('5. Création de campagnes SMS', '5. Campaign Builder'), icon: Megaphone },
    { id: 'single-sms', label: t('6. Envoi individuel', '6. Single SMS'), icon: Send },
    { id: 'bulk-sms', label: t('7. Envoi groupé', '7. Bulk SMS'), icon: Layers },
    { id: 'google-messages', label: t('8. Connexion Google Messages', '8. Google Messages'), icon: MessageSquareShare },
    { id: 'sim-manager', label: t('9. Gestion des cartes SIM', '9. SIM Management'), icon: Smartphone },
    { id: 'history', label: t('10. Historique des envois', '10. History & Reports'), icon: History },
    { id: 'templates', label: t('11. Modèles de messages', '11. Templates'), icon: FileText },
    { id: 'settings', label: t('12. Paramètres', '12. Settings'), icon: Settings },
    { id: 'backup', label: t('13. Sauvegarde et restauration', '13. Backup & Restore'), icon: DatabaseBackup },
    { id: 'help', label: t('14. Aide et assistance', '14. Help & Support'), icon: HelpCircle },
  ];

  // --- ACTIONS EXTRACTION (MODULE 2) ---
  const handleRunTextExtraction = () => {
    const found = extractNumbersFromText(rawExtractText, 'Éditeur texte / OCR simulé', 'Bloc principal');
    setState((prev) => ({
      ...prev,
      extractedItems: [...found, ...prev.extractedItems],
      extractionStats: {
        ...prev.extractionStats,
        extractedCount: (prev.extractionStats?.extractedCount || 0) + found.length,
      },
    }));
    addAudit(`Extraction effectuée : ${found.length} numéro(s) détecté(s).`);
    notify(`${found.length} numéro(s) extrait(s) et analysé(s).`);
  };

  const handleMergeDuplicatesExtracted = () => {
    const seen = new Map();
    let merged = 0;
    const deduped = [];
    for (const item of state.extractedItems) {
      if (!seen.has(item.phone)) {
        seen.set(item.phone, item);
        deduped.push(item);
      } else {
        merged += 1;
      }
    }
    setState((prev) => ({
      ...prev,
      extractedItems: deduped,
      extractionStats: {
        ...prev.extractionStats,
        duplicatesMerged: (prev.extractionStats?.duplicatesMerged || 0) + merged,
      },
    }));
    addAudit(`Fusion des doublons extraits : ${merged} doublon(s) fusionné(s).`);
    notify(`${merged} doublon(s) fusionné(s).`);
  };

  const handleAddExtractedToContacts = () => {
    const selected = state.extractedItems.filter((i) => i.selected && i.status !== 'Invalide');
    if (selected.length === 0) {
      notify('Aucun numéro valide sélectionné.', 'warning');
      return;
    }

    setState((prev) => {
      const existingPhones = new Set(prev.contacts.map((c) => c.phone));
      let added = 0;
      let skippedDupes = 0;
      const newEntries = [];

      selected.forEach((item, idx) => {
        if (existingPhones.has(item.phone)) {
          skippedDupes += 1;
        } else {
          existingPhones.add(item.phone);
          added += 1;
          newEntries.push({
            id: `c-ext-${Date.now()}-${idx}`,
            name: `Contact Extrait ${idx + 1}`,
            firstName: `Contact ${idx + 1}`,
            lastName: '',
            phone: item.phone,
            country: item.country || 'CI',
            operator: item.operator || 'À identifier',
            group: targetGroupForExtracted,
            source: item.sourceFile || 'Extraction',
            addedAt: new Date().toLocaleString('fr-FR'),
            validationStatus: item.status,
            consent: 'À confirmer',
            notes: `Extrait (${item.location || 'N/A'})`,
          });
        }
      });

      notify(`${added} contact(s) ajouté(s) (${skippedDupes} doublon(s) ignoré(s)).`);
      return {
        ...prev,
        contacts: [...newEntries, ...prev.contacts],
      };
    });
    addAudit(`Ajout de contacts extraits vers le groupe "${targetGroupForExtracted}".`);
  };

  const handleExportExtractedCsv = () => {
    const rows = [
      ['No', 'Numero', 'Pays', 'Operateur estime', 'Statut', 'Fichier source', 'Emplacement'],
      ...state.extractedItems.map((item, i) => [
        i + 1,
        item.phone,
        item.country,
        item.operator,
        item.status,
        item.sourceFile,
        item.location,
      ]),
    ];
    const csvContent = rows.map((r) => r.map((v) => `"${String(v || '').replace(/"/g, '""')}"`).join(';')).join('\n');
    const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = 'extraction_numeros_smart_sms.csv';
    a.click();
    URL.revokeObjectURL(url);
    notify('Export CSV téléchargé.');
  };

  // --- ACTIONS IMPORTATION FICHIERS (MODULE 3) ---
  const handleFilesSelected = (fileList) => {
    if (!fileList || fileList.length === 0) return;
    const supportedExts = [
      'jpg', 'jpeg', 'png', 'bmp', 'tiff', 'webp',
      'pdf', 'doc', 'docx', 'xls', 'xlsx', 'csv', 'txt',
    ];

    const queueItems = Array.from(fileList).map((file, idx) => {
      const ext = (file.name.split('.').pop() || '').toLowerCase();
      const isSupported = supportedExts.includes(ext);
      return {
        id: `q-${Date.now()}-${idx}-${Math.random().toString(36).slice(2, 6)}`,
        name: file.name,
        sizeKb: Math.max(1, Math.round(file.size / 1024)),
        ext: ext.toUpperCase() || 'INCONNU',
        status: isSupported ? 'En attente' : 'Erreur (Non pris en charge)',
        progress: isSupported ? 0 : 100,
        extractedCount: 0,
      };
    });

    setState((prev) => ({
      ...prev,
      importQueue: [...queueItems, ...prev.importQueue],
    }));
    notify(`${queueItems.length} fichier(s) ajouté(s) à la file d'attente.`);
  };

  const handleAddSampleBatchFiles = () => {
    const samples = [
      { name: 'factures_clients_abidjan.pdf', sizeKb: 420, ext: 'PDF', status: 'En attente', progress: 0, extractedCount: 0 },
      { name: 'carte_visite_scannee.jpg', sizeKb: 1180, ext: 'JPG', status: 'En attente', progress: 0, extractedCount: 0 },
      { name: 'liste_membres_asso.xlsx', sizeKb: 95, ext: 'XLSX', status: 'En attente', progress: 0, extractedCount: 0 },
      { name: 'archive_corrompue.exe', sizeKb: 12, ext: 'EXE', status: 'Erreur (Non pris en charge)', progress: 100, extractedCount: 0 },
    ];
    setState((prev) => ({
      ...prev,
      importQueue: [...samples, ...prev.importQueue],
    }));
    notify('Lot de fichiers de démonstration ajouté à la file.');
  };

  useEffect(() => {
    if (!isProcessingQueue || isPausedQueue) {
      if (queueTimerRef.current) clearInterval(queueTimerRef.current);
      return;
    }

    queueTimerRef.current = setInterval(() => {
      setState((prev) => {
        const nextQueue = [...prev.importQueue];
        const idx = nextQueue.findIndex((item) => item.status === 'En attente' || item.status === 'En cours');
        if (idx === -1) {
          setIsProcessingQueue(false);
          return prev;
        }
        const current = { ...nextQueue[idx] };
        current.status = 'En cours';
        current.progress = Math.min(100, (current.progress || 0) + 35);

        let newlyExtracted = [];
        if (current.progress >= 100) {
          current.status = 'Terminé';
          const samplePool = [
            `+2250747005119`,
            `+2250142675058`,
            `+2250758112233`,
            `+2250102030405`,
          ];
          const picked = samplePool[idx % samplePool.length];
          current.extractedCount = 2;
          newlyExtracted = extractNumbersFromText(
            `${picked} | +2250504030201`,
            current.name,
            current.ext === 'PDF' ? 'Page 1' : current.ext === 'XLSX' ? 'Feuille1' : 'OCR Zone 1'
          );
        }

        nextQueue[idx] = current;
        return {
          ...prev,
          importQueue: nextQueue,
          extractedItems: [...newlyExtracted, ...prev.extractedItems],
          extractionStats: {
            ...prev.extractionStats,
            extractedCount: (prev.extractionStats?.extractedCount || 0) + newlyExtracted.length,
          },
        };
      });
    }, 550);

    return () => {
      if (queueTimerRef.current) clearInterval(queueTimerRef.current);
    };
  }, [isProcessingQueue, isPausedQueue]);

  // --- ACTIONS CONTACTS (MODULE 4) ---
  const handleAddContact = (e) => {
    e.preventDefault();
    const check = normalizeAndValidatePhone(newContact.phone, state.settings.defaultCountry, state.settings.dialCode);
    if (!check.normalized) {
      notify('Veuillez saisir un numéro de téléphone valide.', 'error');
      return;
    }
    const isDup = state.contacts.some((c) => c.phone === check.normalized);
    if (isDup) {
      notify(`Doublon détecté : ${check.normalized} existe déjà.`, 'warning');
      return;
    }
    const parts = (newContact.name || 'Nouveau Contact').trim().split(/\s+/);
    const contactObj = {
      id: `c-${Date.now()}`,
      name: newContact.name.trim() || 'Nouveau Contact',
      firstName: parts[0] || '',
      lastName: parts.slice(1).join(' ') || '',
      phone: check.normalized,
      country: check.country,
      operator: check.operator,
      group: newContact.group,
      source: 'Ajout manuel',
      addedAt: new Date().toLocaleString('fr-FR'),
      validationStatus: check.status,
      consent: newContact.consent,
      notes: newContact.notes,
    };
    setState((prev) => ({
      ...prev,
      contacts: [contactObj, ...prev.contacts],
    }));
    setNewContact({ ...newContact, name: '', notes: '' });
    addAudit(`Contact ajouté : ${contactObj.name} (${contactObj.phone}).`);
    notify('Contact ajouté au répertoire.');
  };

  const handleAddGroup = () => {
    const trimmed = newGroupName.trim();
    if (!trimmed) return;
    if (state.groups.includes(trimmed)) {
      notify('Ce groupe existe déjà.', 'warning');
      return;
    }
    setState((prev) => ({ ...prev, groups: [...prev.groups, trimmed] }));
    setNewGroupName('');
    notify(`Groupe "${trimmed}" créé.`);
  };

  // --- ENVOI SMS INDIVIDUEL (MODULE 7) ---
  const singleAnalysis = useMemo(() => analyzeSmsSegments(singleMessage), [singleMessage]);
  const singlePreview = useMemo(
    () => applyVariables(singleMessage, { name: singleRecipientName, phone: singleRecipientPhone }, 'Individuel'),
    [singleMessage, singleRecipientName, singleRecipientPhone]
  );

  const executeSingleSmsSend = () => {
    const check = normalizeAndValidatePhone(singleRecipientPhone, 'CI', '+225');
    if (!check.normalized || check.status === 'Invalide') {
      notify('Numéro destinataire invalide.', 'error');
      setConfirmSingleModal(false);
      return;
    }
    if (state.optOutList.includes(check.normalized)) {
      notify('Ce numéro figure sur la liste d’opposition (STOP). Envoi bloqué.', 'error');
      setConfirmSingleModal(false);
      return;
    }

    const simInfo = state.simConfig.sims.find((s) => s.slot === singleSimChoice) || state.simConfig.sims[0];
    if (state.settings.sendingMethod === 'Android Companion SMS' && (!state.connections.androidConnected || !simInfo?.smsAvailable)) {
      notify('Carte SIM ou téléphone Android indisponible. Aucun basculement silencieux effectué.', 'error');
      setConfirmSingleModal(false);
      return;
    }

    const cost = singleAnalysis.segments * (simInfo?.rateXof || 25);
    const entry = {
      id: `log-${Date.now()}`,
      timestamp: new Date().toLocaleString('fr-FR'),
      campaignName: 'Envoi individuel',
      recipient: check.normalized,
      recipientName: singleRecipientName || 'Destinataire direct',
      simUsed: `${simInfo?.slot || singleSimChoice} (${simInfo?.operator || 'Opérateur'})`,
      channel: state.settings.sendingMethod,
      message: singlePreview,
      segments: singleAnalysis.segments,
      estimatedCost: cost,
      status: 'Confirmé livré',
      detail: 'Accepté par le téléphone -> Transmis au réseau -> Confirmé livré',
    };

    setState((prev) => ({
      ...prev,
      history: [entry, ...prev.history],
    }));
    setConfirmSingleModal(false);
    addAudit(`SMS individuel envoyé à ${check.normalized} via ${entry.simUsed}.`);
    notify(`SMS envoyé à ${check.normalized} (${entry.simUsed}).`);
  };

  // --- CAMPAGNE & ENVOI GROUPÉ (MODULES 5 & 8) ---
  const eligibleCampaignRecipients = useMemo(() => {
    const excludedSet = new Set(
      excludedPhonesText
        .split(/[\n,;]+/)
        .map((s) => normalizeAndValidatePhone(s, 'CI', '+225').normalized)
        .filter(Boolean)
    );
    const optOutSet = new Set(state.optOutList);

    return state.contacts.filter((c) => {
      if (campaignGroup !== 'Tous' && c.group !== campaignGroup) return false;
      if (onlyConsented && c.consent !== 'Autorisé') return false;
      if (excludedSet.has(c.phone)) return false;
      if (optOutSet.has(c.phone)) return false;
      return true;
    });
  }, [state.contacts, campaignGroup, onlyConsented, excludedPhonesText, state.optOutList]);

  const campaignAnalysis = useMemo(() => analyzeSmsSegments(campaignMessage), [campaignMessage]);

  const handleSimulateCampaign = () => {
    const simInfo = state.simConfig.sims.find((s) => s.slot === campaignSimChoice) || state.simConfig.sims[0];
    const rate = simInfo?.rateXof || 25;
    const totalSegments = eligibleCampaignRecipients.length * campaignAnalysis.segments;
    const estimatedCost = totalSegments * rate;
    setSimulationReport({
      count: eligibleCampaignRecipients.length,
      segmentsPerSms: campaignAnalysis.segments,
      totalSegments,
      estimatedCost,
      sim: `${simInfo?.slot || campaignSimChoice} (${simInfo?.operator || 'Opérateur'})`,
      samplePreview: applyVariables(
        campaignMessage,
        eligibleCampaignRecipients[0] || { name: 'Kouassi Konan', phone: '+2250747005119' },
        campaignGroup
      ),
    });
    notify('Simulation de campagne générée.');
  };

  const handleStartCampaignQueue = () => {
    if (eligibleCampaignRecipients.length === 0) {
      notify('Aucun destinataire éligible pour cette campagne.', 'warning');
      return;
    }
    const simInfo = state.simConfig.sims.find((s) => s.slot === campaignSimChoice) || state.simConfig.sims[0];
    if (state.settings.sendingMethod === 'Android Companion SMS' && (!state.connections.androidConnected || !simInfo?.smsAvailable)) {
      notify('SIM sélectionnée ou téléphone indisponible : envoi suspendu sans bascule automatique.', 'error');
      return;
    }

    const queue = eligibleCampaignRecipients.map((c, idx) => ({
      id: `cq-${Date.now()}-${idx}`,
      campaignName,
      contactId: c.id,
      name: c.name,
      phone: c.phone,
      group: c.group,
      simSlot: simInfo?.slot || campaignSimChoice,
      operator: simInfo?.operator || c.operator,
      rateXof: simInfo?.rateXof || 25,
      message: applyVariables(campaignMessage, c, campaignGroup),
      segments: campaignAnalysis.segments,
      status: 'En attente',
      reason: '',
    }));

    setCampaignQueue(queue);
    setCampaignRunning(true);
    setActiveNav('bulk-sms');
    addAudit(`Campagne "${campaignName}" lancée (${queue.length} destinataires) sur ${simInfo?.slot}.`);
    notify(`Campagne "${campaignName}" démarrée (${queue.length} SMS en file).`);
  };

  useEffect(() => {
    if (!campaignRunning) {
      if (campaignTimerRef.current) clearInterval(campaignTimerRef.current);
      return;
    }

    const delayMs = Math.max(800, (state.settings.campaignIntervalSec || 2) * 1000);
    campaignTimerRef.current = setInterval(() => {
      setCampaignQueue((prevQueue) => {
        const idx = prevQueue.findIndex((item) => item.status === 'En attente');
        if (idx === -1) {
          setCampaignRunning(false);
          return prevQueue;
        }

        const nextQueue = [...prevQueue];
        const current = { ...nextQueue[idx] };
        // Simulation réaliste : 85% Confirmé livré, 10% Transmis au réseau (statut incertain de livraison finale), 5% Échec réseau
        const roll = Math.random();
        let finalStatus = 'Confirmé livré';
        let detail = 'Accepté par le téléphone -> Transmis au réseau -> Confirmé livré';
        let reason = '';

        if (roll > 0.95) {
          finalStatus = 'Échec';
          reason = 'Échec de soumission réseau / numéro temporairement injoignable';
          detail = reason;
        } else if (roll > 0.85) {
          finalStatus = 'Transmis au réseau';
          reason = 'Accusé de livraison final en attente (statut incertain : pas de double envoi auto)';
          detail = 'Accepté par le téléphone -> Transmis au réseau';
        }

        current.status = finalStatus;
        current.reason = reason;
        nextQueue[idx] = current;

        const logEntry = {
          id: `log-${Date.now()}-${idx}`,
          timestamp: new Date().toLocaleString('fr-FR'),
          campaignName: current.campaignName,
          recipient: current.phone,
          recipientName: current.name,
          simUsed: `${current.simSlot} (${current.operator})`,
          channel: state.settings.sendingMethod,
          message: current.message,
          segments: current.segments,
          estimatedCost: current.segments * current.rateXof,
          status: finalStatus,
          detail,
        };

        setState((prev) => ({
          ...prev,
          history: [logEntry, ...prev.history],
        }));

        return nextQueue;
      });
    }, delayMs);

    return () => {
      if (campaignTimerRef.current) clearInterval(campaignTimerRef.current);
    };
  }, [campaignRunning, state.settings.campaignIntervalSec, state.settings.sendingMethod]);

  const handleManualRetryItem = (itemId) => {
    setCampaignQueue((prev) =>
      prev.map((item) => {
        if (item.id !== itemId) return item;
        if (item.status === 'Transmis au réseau') {
          notify('Statut incertain (déjà transmis au réseau) : évitement de double envoi automatique.', 'warning');
          return item;
        }
        const retryLog = {
          id: `log-retry-${Date.now()}`,
          timestamp: new Date().toLocaleString('fr-FR'),
          campaignName: `${item.campaignName} (Relance manuelle)`,
          recipient: item.phone,
          recipientName: item.name,
          simUsed: `${item.simSlot} (${item.operator})`,
          channel: state.settings.sendingMethod,
          message: item.message,
          segments: item.segments,
          estimatedCost: item.segments * item.rateXof,
          status: 'Confirmé livré',
          detail: 'Relance manuelle réussie -> Confirmé livré',
        };
        setState((s) => ({ ...s, history: [retryLog, ...s.history] }));
        notify(`Nouvelle tentative réussie pour ${item.phone}.`);
        return { ...item, status: 'Confirmé livré', reason: '' };
      })
    );
  };

  // --- FILTRES CONTACTS & HISTORIQUE ---
  const filteredContacts = useMemo(() => {
    return state.contacts
      .filter((c) => {
        if (contactGroupFilter !== 'Tous' && c.group !== contactGroupFilter) return false;
        if (contactOperatorFilter !== 'Tous' && !c.operator.toLowerCase().includes(contactOperatorFilter.toLowerCase())) {
          return false;
        }
        if (contactSearch.trim()) {
          const q = contactSearch.toLowerCase();
          return (
            c.name.toLowerCase().includes(q) ||
            c.phone.toLowerCase().includes(q) ||
            c.operator.toLowerCase().includes(q) ||
            (c.notes || '').toLowerCase().includes(q)
          );
        }
        return true;
      })
      .sort((a, b) => {
        const cmp = a.name.localeCompare(b.name, 'fr');
        return contactSortAsc ? cmp : -cmp;
      });
  }, [state.contacts, contactGroupFilter, contactOperatorFilter, contactSearch, contactSortAsc]);

  const filteredHistory = useMemo(() => {
    return state.history.filter((h) => {
      if (historyStatusFilter !== 'Tous' && h.status !== historyStatusFilter) return false;
      if (historySearch.trim()) {
        const q = historySearch.toLowerCase();
        return (
          h.recipient.toLowerCase().includes(q) ||
          h.campaignName.toLowerCase().includes(q) ||
          h.message.toLowerCase().includes(q) ||
          h.simUsed.toLowerCase().includes(q)
        );
      }
      return true;
    });
  }, [state.history, historyStatusFilter, historySearch]);

  const isDark = state.theme === 'dark';

  return (
    <div className={`min-h-screen flex flex-col ${isDark ? 'bg-slate-950 text-slate-100' : 'bg-slate-100 text-slate-900'} font-sans antialiased`}>
      {/* Barre supérieure type logiciel bureau Windows */}
      <header className={`sticky top-0 z-30 border-b ${isDark ? 'bg-slate-900/95 border-slate-800' : 'bg-white/95 border-slate-200'} backdrop-blur px-4 py-2.5 flex flex-wrap items-center justify-between gap-3`}>
        <div className="flex items-center gap-3">
          <div className="h-9 w-9 rounded-xl bg-gradient-to-br from-emerald-600 to-teal-700 flex items-center justify-center text-white font-bold shadow-sm">
            SMS
          </div>
          <div>
            <div className="flex items-center gap-2">
              <span className="font-bold tracking-tight text-sm sm:text-base">SMART SMS MANAGER</span>
              <span className="text-[11px] font-semibold px-2 py-0.5 rounded-full bg-emerald-500/15 text-emerald-600 dark:text-emerald-400 border border-emerald-500/30">
                v2.4 • +225 CI
              </span>
            </div>
            <p className="text-xs text-slate-500 dark:text-slate-400">
              {t('Extraction • Contacts • Android & Google Messages • Campagnes', 'Extraction • Contacts • Android & Google Messages • Campaigns')}
            </p>
          </div>
        </div>

        {/* Numéros principaux actifs + Sélecteur rapide SIM + Langue + Thème */}
        <div className="flex flex-wrap items-center gap-2">
          <div className={`hidden xl:flex items-center gap-2 text-xs px-3 py-1.5 rounded-lg border ${isDark ? 'bg-slate-800/80 border-slate-700 text-slate-300' : 'bg-slate-50 border-slate-200 text-slate-700'}`}>
            <span className="font-semibold text-emerald-600 dark:text-emerald-400">Lignes :</span>
            <button
              onClick={() => {
                setSingleRecipientPhone('+2250747005119');
                setSingleRecipientName('Kouassi Konan (Ligne Principale 1)');
                setActiveNav('single-sms');
              }}
              className="hover:underline font-mono"
              title="Utiliser pour un SMS individuel"
            >
              +2250747005119
            </button>
            <span>•</span>
            <button
              onClick={() => {
                setSingleRecipientPhone('+2250142675058');
                setSingleRecipientName('Diabaté Aminata (Ligne Principale 2)');
                setActiveNav('single-sms');
              }}
              className="hover:underline font-mono"
              title="Utiliser pour un SMS individuel"
            >
              +2250142675058
            </button>
          </div>

          <button
            onClick={() =>
              setState((prev) => ({ ...prev, lang: prev.lang === 'fr' ? 'en' : 'fr' }))
            }
            className={`flex items-center gap-1.5 px-3 py-1.5 rounded-lg text-xs font-medium border transition ${isDark ? 'bg-slate-800 border-slate-700 hover:bg-slate-700' : 'bg-white border-slate-200 hover:bg-slate-50'}`}
          >
            <Globe className="w-3.5 h-3.5 text-sky-500" />
            {state.lang.toUpperCase()}
          </button>

          <button
            onClick={() =>
              setState((prev) => ({ ...prev, theme: prev.theme === 'dark' ? 'light' : 'dark' }))
            }
            className={`p-2 rounded-lg border transition ${isDark ? 'bg-slate-800 border-slate-700 hover:bg-slate-700 text-amber-400' : 'bg-white border-slate-200 hover:bg-slate-50 text-slate-700'}`}
            title={t('Changer de thème', 'Toggle theme')}
          >
            {isDark ? <Sun className="w-4 h-4" /> : <Moon className="w-4 h-4" />}
          </button>
        </div>
      </header>

      {/* Notification Toast */}
      {toast && (
        <div className="fixed bottom-5 right-5 z-50 max-w-md">
          <div
            className={`flex items-center gap-2.5 px-4 py-3 rounded-xl shadow-lg border text-sm font-medium ${
              toast.type === 'error'
                ? 'bg-rose-600 text-white border-rose-500'
                : toast.type === 'warning'
                ? 'bg-amber-500 text-slate-950 border-amber-400'
                : 'bg-emerald-600 text-white border-emerald-500'
            }`}
          >
            {toast.type === 'error' ? (
              <XCircle className="w-4 h-4 shrink-0" />
            ) : toast.type === 'warning' ? (
              <AlertTriangle className="w-4 h-4 shrink-0" />
            ) : (
              <CheckCircle2 className="w-4 h-4 shrink-0" />
            )}
            <span>{toast.message}</span>
          </div>
        </div>
      )}

      {/* Corps principal : Barre latérale des 14 modules + Zone de travail */}
      <div className="flex-1 flex flex-col lg:flex-row min-h-0">
        <aside className={`w-full lg:w-72 shrink-0 border-b lg:border-b-0 lg:border-r ${isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200'} p-3 overflow-y-auto`}>
          <div className="text-[11px] font-semibold uppercase tracking-wider text-slate-400 px-3 mb-2">
            {t('Modules fonctionnels (1 à 14)', 'Functional Modules (1 to 14)')}
          </div>
          <nav className="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-1 gap-1">
            {navItems.map((item) => {
              const Icon = item.icon;
              const active = activeNav === item.id;
              return (
                <button
                  key={item.id}
                  onClick={() => setActiveNav(item.id)}
                  className={`flex items-center gap-2.5 px-3 py-2 rounded-xl text-xs sm:text-sm font-medium text-left transition ${
                    active
                      ? 'bg-emerald-600 text-white shadow-sm'
                      : isDark
                      ? 'text-slate-300 hover:bg-slate-800'
                      : 'text-slate-700 hover:bg-slate-100'
                  }`}
                >
                  <Icon className="w-4 h-4 shrink-0" />
                  <span className="truncate">{item.label}</span>
                </button>
              );
            })}
          </nav>

          {/* Résumé État Matériel / SIM en bas de barre latérale */}
          <div className={`mt-4 p-3 rounded-xl border text-xs space-y-1.5 ${isDark ? 'bg-slate-800/60 border-slate-700' : 'bg-slate-50 border-slate-200'}`}>
            <div className="flex items-center justify-between">
              <span className="text-slate-500 dark:text-slate-400">Téléphone Android</span>
              <span className={`font-semibold ${state.connections.androidConnected ? 'text-emerald-500' : 'text-rose-500'}`}>
                {state.connections.androidConnected ? 'Connecté' : 'Déconnecté'}
              </span>
            </div>
            <div className="flex items-center justify-between">
              <span className="text-slate-500 dark:text-slate-400">Google Messages</span>
              <span className={`font-semibold ${state.connections.googleMessagesConnected ? 'text-sky-500' : 'text-amber-500'}`}>
                {state.connections.googleMessagesConnected ? 'Associé' : 'Non associé'}
              </span>
            </div>
            <div className="flex items-center justify-between">
              <span className="text-slate-500 dark:text-slate-400">SIM sélectionnée</span>
              <span className="font-semibold text-emerald-600 dark:text-emerald-400">{state.simConfig.selectedMode}</span>
            </div>
          </div>
        </aside>

        {/* Contenu du module actif */}
        <main className="flex-1 p-4 sm:p-6 overflow-y-auto max-w-7xl w-full mx-auto space-y-6">
          {/* MODULE 1 : TABLEAU DE BORD */}
          {activeNav === 'dashboard' && (
            <section className="space-y-6">
              <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                <div>
                  <h1 className="text-xl sm:text-2xl font-bold tracking-tight">
                    {t('Tableau de bord — Smart SMS Manager', 'Dashboard — Smart SMS Manager')}
                  </h1>
                  <p className="text-sm text-slate-500 dark:text-slate-400">
                    {t(
                      'Vue d’ensemble des contacts, extractions, états des lignes SMS et campagnes en cours.',
                      'Overview of contacts, extractions, SMS line statuses, and campaigns.'
                    )}
                  </p>
                </div>
                <div className="flex flex-wrap gap-2">
                  <button
                    onClick={() => setActiveNav('extract')}
                    className="px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs sm:text-sm font-medium flex items-center gap-1.5 shadow-sm"
                  >
                    <ScanSearch className="w-4 h-4" />
                    {t('Extraire des numéros', 'Extract Numbers')}
                  </button>
                  <button
                    onClick={() => setActiveNav('single-sms')}
                    className={`px-3.5 py-2 rounded-xl border text-xs sm:text-sm font-medium flex items-center gap-1.5 ${isDark ? 'bg-slate-800 border-slate-700 hover:bg-slate-700' : 'bg-white border-slate-200 hover:bg-slate-50'}`}
                  >
                    <Send className="w-4 h-4 text-emerald-600" />
                    {t('SMS individuel', 'Single SMS')}
                  </button>
                </div>
              </div>

              {/* Cartes KPI exigées par le Module 1 */}
              <div className="grid grid-cols-2 md:grid-cols-3 xl:grid-cols-5 gap-4">
                <KpiCard dark={isDark} label="Contacts enregistrés" value={kpis.totalContacts} accent="emerald" />
                <KpiCard dark={isDark} label="Numéros extraits" value={kpis.extractedTotal} accent="sky" />
                <KpiCard dark={isDark} label="Numéros valides" value={kpis.validExtracted} accent="teal" />
                <KpiCard dark={isDark} label="Doublons détectés" value={kpis.duplicatesDetected} accent="amber" />
                <KpiCard dark={isDark} label="SMS envoyés" value={kpis.sentCount} accent="indigo" />
                <KpiCard dark={isDark} label="SMS en attente" value={kpis.pendingCount} accent="slate" />
                <KpiCard dark={isDark} label="SMS échoués" value={kpis.failedCount} accent="rose" />
                <KpiCard
                  dark={isDark}
                  label="État téléphone"
                  value={state.connections.androidConnected ? 'Connecté' : 'Hors ligne'}
                  accent={state.connections.androidConnected ? 'emerald' : 'rose'}
                />
                <KpiCard
                  dark={isDark}
                  label="Google Messages"
                  value={state.connections.googleMessagesConnected ? 'Actif' : 'Inactif'}
                  accent={state.connections.googleMessagesConnected ? 'sky' : 'amber'}
                />
                <KpiCard dark={isDark} label="Carte SIM active" value={state.simConfig.selectedMode} accent="emerald" />
              </div>

              {/* Numéros principaux + Derniers envois */}
              <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
                <div className={`p-5 rounded-2xl border ${isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200'} space-y-4`}>
                  <h2 className="font-semibold text-base flex items-center gap-2">
                    <Smartphone className="w-4 h-4 text-emerald-600" />
                    {t('Numéros principaux configurés pour les envois SMS', 'Primary SMS Numbers Configured')}
                  </h2>
                  <div className="space-y-3">
                    {[
                      { phone: '+2250747005119', label: 'Ligne Principale #1 — Kouassi Konan', sim: 'SIM 1 (Orange CI)' },
                      { phone: '+2250142675058', label: 'Ligne Principale #2 — Diabaté Aminata', sim: 'SIM 2 (Moov Africa CI)' },
                    ].map((line) => (
                      <div
                        key={line.phone}
                        className={`p-3.5 rounded-xl border flex flex-col sm:flex-row sm:items-center justify-between gap-2 ${isDark ? 'bg-slate-800/60 border-slate-700' : 'bg-slate-50 border-slate-200'}`}
                      >
                        <div>
                          <div className="font-mono font-bold text-sm text-emerald-600 dark:text-emerald-400">{line.phone}</div>
                          <div className="text-xs text-slate-500 dark:text-slate-400">
                            {line.label} • {line.sim}
                          </div>
                        </div>
                        <button
                          onClick={() => {
                            setSingleRecipientPhone(line.phone);
                            setActiveNav('single-sms');
                          }}
                          className="px-3 py-1.5 rounded-lg bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-medium self-start sm:self-auto"
                        >
                          {t('Envoyer un SMS', 'Send SMS')}
                        </button>
                      </div>
                    ))}
                  </div>
                </div>

                <div className={`p-5 rounded-2xl border ${isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200'} space-y-4`}>
                  <div className="flex items-center justify-between">
                    <h2 className="font-semibold text-base flex items-center gap-2">
                      <History className="w-4 h-4 text-sky-500" />
                      {t('Dernières activités SMS', 'Recent SMS Activity')}
                    </h2>
                    <button
                      onClick={() => setActiveNav('history')}
                      className="text-xs text-emerald-600 dark:text-emerald-400 hover:underline font-medium"
                    >
                      {t('Tout voir', 'View all')}
                    </button>
                  </div>
                  <div className="space-y-2.5">
                    {state.history.slice(0, 4).map((h) => (
                      <div
                        key={h.id}
                        className={`p-3 rounded-xl border text-xs flex items-start justify-between gap-3 ${isDark ? 'bg-slate-800/50 border-slate-800' : 'bg-slate-50 border-slate-100'}`}
                      >
                        <div className="min-w-0">
                          <div className="font-mono font-semibold">{h.recipient} <span className="font-sans font-normal text-slate-400">• {h.simUsed}</span></div>
                          <p className="text-slate-600 dark:text-slate-300 truncate mt-0.5">{h.message}</p>
                          <span className="text-[11px] text-slate-400">{h.timestamp}</span>
                        </div>
                        <StatusBadge status={h.status} />
                      </div>
                    ))}
                  </div>
                </div>
              </div>
            </section>
          )}

          {/* MODULE 2 : EXTRACTION DE NUMÉROS */}
          {activeNav === 'extract' && (
            <section className="space-y-6">
              <div>
                <h1 className="text-xl sm:text-2xl font-bold">{t('Extraction intelligente de numéros', 'Intelligent Number Extraction')}</h1>
                <p className="text-sm text-slate-500 dark:text-slate-400">
                  {t(
                    'Priorité Côte d’Ivoire (+225 / 10 chiffres, opérateurs Orange CI, MTN CI, Moov Africa CI) + numéros internationaux, espaces, tirets, parenthèses et multi-lignes.',
                    'Priority Côte d’Ivoire (+225 / 10 digits, Orange CI, MTN CI, Moov Africa CI) + international, spaces, dashes, parentheses & multi-line.'
                  )}
                </p>
              </div>

              <div className={`p-5 rounded-2xl border ${isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200'} space-y-4`}>
                <div className="flex items-center justify-between flex-wrap gap-2">
                  <label className="text-sm font-semibold">
                    {t('Texte source / Contenu OCR / Données collées', 'Source Text / OCR Output / Pasted Data')}
                  </label>
                  <div className="flex gap-2">
                    <button
                      onClick={() =>
                        setRawExtractText(
                          'Appel urgent : +225 07 47 00 51 19 et (01) 42-67-50-58. Client Sénégal : +221 78 555 12 34. Doublon : +2250747005119.'
                        )
                      }
                      className={`px-3 py-1.5 rounded-lg text-xs border ${isDark ? 'bg-slate-800 border-slate-700' : 'bg-slate-50 border-slate-200'}`}
                    >
                      {t('Charger exemple CI + Intl', 'Load CI + Intl Sample')}
                    </button>
                    <button
                      onClick={handleRunTextExtraction}
                      className="px-4 py-1.5 rounded-lg bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold flex items-center gap-1.5"
                    >
                      <ScanSearch className="w-4 h-4" />
                      {t('Lancer l’extraction', 'Run Extraction')}
                    </button>
                  </div>
                </div>
                <textarea
                  rows={5}
                  value={rawExtractText}
                  onChange={(e) => setRawExtractText(e.target.value)}
                  className={`w-full rounded-xl border p-3 text-sm font-mono focus:outline-none focus:ring-2 focus:ring-emerald-500 ${isDark ? 'bg-slate-950 border-slate-800 text-slate-100' : 'bg-slate-50 border-slate-200 text-slate-900'}`}
                />
              </div>

              {/* Barre d'actions sur les résultats extraits */}
              <div className={`p-4 rounded-2xl border ${isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200'} flex flex-wrap items-center justify-between gap-3`}>
                <div className="flex flex-wrap items-center gap-2">
                  {['Tous', 'Valide', 'À vérifier', 'Invalide'].map((st) => (
                    <button
                      key={st}
                      onClick={() => setExtractFilter(st)}
                      className={`px-3 py-1.5 rounded-lg text-xs font-medium border ${
                        extractFilter === st
                          ? 'bg-emerald-600 text-white border-emerald-600'
                          : isDark
                          ? 'bg-slate-800 border-slate-700 text-slate-300'
                          : 'bg-slate-50 border-slate-200 text-slate-700'
                      }`}
                    >
                      {st}
                    </button>
                  ))}
                </div>

                <div className="flex flex-wrap items-center gap-2">
                  <button
                    onClick={() =>
                      setState((prev) => ({
                        ...prev,
                        extractedItems: prev.extractedItems.map((i) => ({ ...i, selected: true })),
                      }))
                    }
                    className={`px-3 py-1.5 rounded-lg text-xs border ${isDark ? 'bg-slate-800 border-slate-700' : 'bg-slate-50 border-slate-200'}`}
                  >
                    {t('Tout sélectionner', 'Select All')}
                  </button>
                  <button
                    onClick={handleMergeDuplicatesExtracted}
                    className={`px-3 py-1.5 rounded-lg text-xs border ${isDark ? 'bg-slate-800 border-slate-700' : 'bg-slate-50 border-slate-200'}`}
                  >
                    {t('Fusionner doublons', 'Merge Duplicates')}
                  </button>
                  <select
                    value={targetGroupForExtracted}
                    onChange={(e) => setTargetGroupForExtracted(e.target.value)}
                    className={`px-2.5 py-1.5 rounded-lg text-xs border ${isDark ? 'bg-slate-800 border-slate-700' : 'bg-white border-slate-200'}`}
                  >
                    {state.groups.map((g) => (
                      <option key={g} value={g}>{g}</option>
                    ))}
                  </select>
                  <button
                    onClick={handleAddExtractedToContacts}
                    className="px-3 py-1.5 rounded-lg bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold"
                  >
                    {t('Ajouter aux contacts', 'Add to Contacts')}
                  </button>
                  <button
                    onClick={handleExportExtractedCsv}
                    className="px-3 py-1.5 rounded-lg bg-sky-600 hover:bg-sky-700 text-white text-xs font-semibold flex items-center gap-1"
                  >
                    <Download className="w-3.5 h-3.5" />
                    CSV
                  </button>
                </div>
              </div>

              {/* Tableau de résultats conforme au cahier des charges */}
              <div className={`rounded-2xl border overflow-hidden ${isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200'}`}>
                <div className="overflow-x-auto">
                  <table className="w-full text-xs sm:text-sm text-left">
                    <thead className={`${isDark ? 'bg-slate-800/80 text-slate-300' : 'bg-slate-50 text-slate-600'} border-b ${isDark ? 'border-slate-800' : 'border-slate-200'}`}>
                      <tr>
                        <th className="p-3 w-10">Sel.</th>
                        <th className="p-3">N°</th>
                        <th className="p-3">Numéro de téléphone</th>
                        <th className="p-3">Pays</th>
                        <th className="p-3">Opérateur estimé</th>
                        <th className="p-3">Statut</th>
                        <th className="p-3">Source / Page</th>
                        <th className="p-3 text-right">Actions</th>
                      </tr>
                    </thead>
                    <tbody className={`divide-y ${isDark ? 'divide-slate-800' : 'divide-slate-100'}`}>
                      {state.extractedItems
                        .filter((item) => extractFilter === 'Tous' || item.status === extractFilter)
                        .map((item, idx) => (
                          <tr key={item.id} className={isDark ? 'hover:bg-slate-800/40' : 'hover:bg-slate-50/70'}>
                            <td className="p-3">
                              <input
                                type="checkbox"
                                checked={!!item.selected}
                                onChange={(e) => {
                                  const checked = e.target.checked;
                                  setState((prev) => ({
                                    ...prev,
                                    extractedItems: prev.extractedItems.map((x) =>
                                      x.id === item.id ? { ...x, selected: checked } : x
                                    ),
                                  }));
                                }}
                                className="rounded accent-emerald-600"
                              />
                            </td>
                            <td className="p-3 font-mono text-slate-400">{idx + 1}</td>
                            <td className="p-3 font-mono font-semibold">
                              {editingExtractedId === item.id ? (
                                <div className="flex items-center gap-1.5">
                                  <input
                                    type="text"
                                    value={editingExtractedValue}
                                    onChange={(e) => setEditingExtractedValue(e.target.value)}
                                    className={`px-2 py-1 rounded border text-xs ${isDark ? 'bg-slate-950 border-slate-700' : 'bg-white border-slate-300'}`}
                                  />
                                  <button
                                    onClick={() => {
                                      const recheck = normalizeAndValidatePhone(editingExtractedValue, 'CI', '+225');
                                      setState((prev) => ({
                                        ...prev,
                                        extractedItems: prev.extractedItems.map((x) =>
                                          x.id === item.id
                                            ? {
                                                ...x,
                                                phone: recheck.normalized || editingExtractedValue,
                                                country: recheck.country,
                                                operator: recheck.operator,
                                                status: recheck.status,
                                                reason: recheck.reason,
                                              }
                                            : x
                                        ),
                                      }));
                                      setEditingExtractedId(null);
                                      notify('Numéro mis à jour et re-validé.');
                                    }}
                                    className="px-2 py-1 rounded bg-emerald-600 text-white text-xs"
                                  >
                                    OK
                                  </button>
                                </div>
                              ) : (
                                item.phone
                              )}
                            </td>
                            <td className="p-3">{item.country}</td>
                            <td className="p-3">{item.operator}</td>
                            <td className="p-3">
                              <StatusBadge status={item.status} />
                            </td>
                            <td className="p-3 text-xs text-slate-500 dark:text-slate-400">
                              {item.sourceFile} • {item.location}
                            </td>
                            <td className="p-3 text-right whitespace-nowrap space-x-1">
                              <button
                                onClick={() => {
                                  setEditingExtractedId(item.id);
                                  setEditingExtractedValue(item.phone);
                                }}
                                className="p-1.5 rounded-lg hover:bg-slate-200 dark:hover:bg-slate-700"
                                title="Modifier"
                              >
                                <Edit3 className="w-3.5 h-3.5" />
                              </button>
                              <button
                                onClick={() =>
                                  setState((prev) => ({
                                    ...prev,
                                    extractedItems: prev.extractedItems.filter((x) => x.id !== item.id),
                                  }))
                                }
                                className="p-1.5 rounded-lg hover:bg-rose-100 dark:hover:bg-rose-950 text-rose-600"
                                title="Supprimer"
                              >
                                <Trash2 className="w-3.5 h-3.5" />
                              </button>
                            </td>
                          </tr>
                        ))}
                      {state.extractedItems.length === 0 && (
                        <tr>
                          <td colSpan={8} className="p-8 text-center text-slate-400">
                            {t('Aucun numéro extrait pour le moment. Collez un texte ou lancez l’extraction.', 'No numbers extracted yet.')}
                          </td>
                        </tr>
                      )}
                    </tbody>
                  </table>
                </div>
              </div>
            </section>
          )}

          {/* MODULE 3 : IMPORTATION DES FICHIERS */}
          {activeNav === 'import' && (
            <section className="space-y-6">
              <div>
                <h1 className="text-xl sm:text-2xl font-bold">{t('Importation et file d’attente des fichiers', 'File Import & Processing Queue')}</h1>
                <p className="text-sm text-slate-500 dark:text-slate-400">
                  {t(
                    'Images (JPG, PNG, BMP, TIFF, WEBP), PDF, Word (DOC/DOCX), Excel (XLS/XLSX/CSV) avec barre de progression, pause/reprise et détection des fichiers illisibles.',
                    'Images, PDF, Word, Excel/CSV with progress bar, pause/resume, and unreadable file detection.'
                  )}
                </p>
              </div>

              {/* Zone glisser-déposer */}
              <div
                onDragOver={(e) => e.preventDefault()}
                onDrop={(e) => {
                  e.preventDefault();
                  handleFilesSelected(e.dataTransfer.files);
                }}
                className={`p-8 rounded-2xl border-2 border-dashed text-center space-y-3 ${isDark ? 'bg-slate-900 border-slate-700' : 'bg-white border-slate-300'}`}
              >
                <FolderUp className="w-10 h-10 mx-auto text-emerald-600" />
                <div className="font-semibold text-base">
                  {t('Glissez-déposez vos fichiers ou dossiers ici', 'Drag and drop your files or folders here')}
                </div>
                <p className="text-xs text-slate-500 dark:text-slate-400">
                  JPG, JPEG, PNG, BMP, TIFF, WEBP, PDF, DOC, DOCX, XLS, XLSX, CSV
                </p>
                <input
                  ref={fileInputRef}
                  type="file"
                  multiple
                  className="hidden"
                  onChange={(e) => handleFilesSelected(e.target.files)}
                />
                <div className="flex flex-wrap justify-center gap-2 pt-2">
                  <button
                    onClick={() => fileInputRef.current?.click()}
                    className="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs sm:text-sm font-medium"
                  >
                    {t('Ajouter des fichiers', 'Add Files')}
                  </button>
                  <button
                    onClick={handleAddSampleBatchFiles}
                    className={`px-4 py-2 rounded-xl border text-xs sm:text-sm font-medium ${isDark ? 'bg-slate-800 border-slate-700' : 'bg-slate-50 border-slate-200'}`}
                  >
                    {t('Ajouter un lot de démonstration', 'Add Sample Batch')}
                  </button>
                </div>
              </div>

              {/* Contrôles de file d'attente */}
              <div className={`p-4 rounded-2xl border ${isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200'} flex flex-wrap items-center justify-between gap-3`}>
                <div className="flex items-center gap-2">
                  <button
                    onClick={() => {
                      setIsProcessingQueue(true);
                      setIsPausedQueue(false);
                    }}
                    disabled={isProcessingQueue && !isPausedQueue}
                    className="px-3.5 py-2 rounded-xl bg-emerald-600 disabled:opacity-50 text-white text-xs font-semibold flex items-center gap-1.5"
                  >
                    <Play className="w-3.5 h-3.5" />
                    {t('Lancer l’analyse', 'Start Analysis')}
                  </button>
                  <button
                    onClick={() => setIsPausedQueue((p) => !p)}
                    disabled={!isProcessingQueue}
                    className="px-3.5 py-2 rounded-xl bg-amber-500 disabled:opacity-50 text-slate-950 text-xs font-semibold flex items-center gap-1.5"
                  >
                    <Pause className="w-3.5 h-3.5" />
                    {isPausedQueue ? t('Reprendre', 'Resume') : t('Suspendre', 'Pause')}
                  </button>
                  <button
                    onClick={() => {
                      setIsProcessingQueue(false);
                      setIsPausedQueue(false);
                    }}
                    className="px-3.5 py-2 rounded-xl bg-rose-600 text-white text-xs font-semibold flex items-center gap-1.5"
                  >
                    <Square className="w-3.5 h-3.5" />
                    {t('Annuler', 'Cancel')}
                  </button>
                </div>
                <span className="text-xs text-slate-500 dark:text-slate-400">
                  {state.importQueue.length} {t('élément(s) dans la file', 'item(s) in queue')}
                </span>
              </div>

              {/* Liste de la file d'attente */}
              <div className="space-y-2.5">
                {state.importQueue.map((q) => (
                  <div
                    key={q.id}
                    className={`p-4 rounded-xl border ${isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200'} space-y-2`}
                  >
                    <div className="flex items-center justify-between gap-2 text-xs sm:text-sm">
                      <div className="font-medium truncate">
                        {q.name}{' '}
                        <span className="text-xs text-slate-400">
                          ({q.ext} • {q.sizeKb} Ko)
                        </span>
                      </div>
                      <StatusBadge status={q.status} />
                    </div>
                    <div className={`w-full h-2 rounded-full overflow-hidden ${isDark ? 'bg-slate-800' : 'bg-slate-100'}`}>
                      <div
                        className={`h-full transition-all ${q.status.startsWith('Erreur') ? 'bg-rose-500' : 'bg-emerald-600'}`}
                        style={{ width: `${q.progress || 0}%` }}
                      />
                    </div>
                  </div>
                ))}
              </div>
            </section>
          )}

          {/* MODULE 4 : GESTION DES CONTACTS */}
          {activeNav === 'contacts' && (
            <section className="space-y-6">
              <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                <div>
                  <h1 className="text-xl sm:text-2xl font-bold">{t('Répertoire et base de contacts', 'Contact Database & Groups')}</h1>
                  <p className="text-sm text-slate-500 dark:text-slate-400">
                    {t(
                      'Groupes personnalisables, statut de consentement SMS, détection des doublons et export CSV/VCF.',
                      'Customizable groups, SMS consent status, duplicate detection, and CSV/VCF export.'
                    )}
                  </p>
                </div>
                <div className="flex gap-2">
                  <input
                    type="text"
                    placeholder={t('Nouveau groupe...', 'New group...')}
                    value={newGroupName}
                    onChange={(e) => setNewGroupName(e.target.value)}
                    className={`px-3 py-1.5 rounded-xl border text-xs ${isDark ? 'bg-slate-900 border-slate-700' : 'bg-white border-slate-200'}`}
                  />
                  <button
                    onClick={handleAddGroup}
                    className="px-3 py-1.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold flex items-center gap-1"
                  >
                    <Plus className="w-3.5 h-3.5" />
                    {t('Groupe', 'Group')}
                  </button>
                </div>
              </div>

              {/* Formulaire d'ajout rapide */}
              <form
                onSubmit={handleAddContact}
                className={`p-4 rounded-2xl border ${isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200'} grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-3`}
              >
                <input
                  type="text"
                  placeholder={t('Nom et prénom', 'Full Name')}
                  value={newContact.name}
                  onChange={(e) => setNewContact({ ...newContact, name: e.target.value })}
                  className={`px-3 py-2 rounded-xl border text-sm ${isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'}`}
                />
                <input
                  type="text"
                  placeholder="+2250747005119"
                  value={newContact.phone}
                  onChange={(e) => setNewContact({ ...newContact, phone: e.target.value })}
                  className={`px-3 py-2 rounded-xl border text-sm font-mono ${isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'}`}
                />
                <select
                  value={newContact.group}
                  onChange={(e) => setNewContact({ ...newContact, group: e.target.value })}
                  className={`px-3 py-2 rounded-xl border text-sm ${isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'}`}
                >
                  {state.groups.map((g) => (
                    <option key={g} value={g}>{g}</option>
                  ))}
                </select>
                <select
                  value={newContact.consent}
                  onChange={(e) => setNewContact({ ...newContact, consent: e.target.value })}
                  className={`px-3 py-2 rounded-xl border text-sm ${isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'}`}
                >
                  <option value="Autorisé">Consentement : Autorisé</option>
                  <option value="À confirmer">Consentement : À confirmer</option>
                  <option value="Refusé">Consentement : Refusé</option>
                </select>
                <button
                  type="submit"
                  className="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-semibold flex items-center justify-center gap-1.5"
                >
                  <Plus className="w-4 h-4" />
                  {t('Ajouter', 'Add Contact')}
                </button>
              </form>

              {/* Filtres et recherche */}
              <div className={`p-4 rounded-2xl border ${isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200'} flex flex-wrap items-center justify-between gap-3`}>
                <div className="flex flex-wrap items-center gap-2 flex-1 min-w-[220px]">
                  <div className="relative flex-1 min-w-[180px]">
                    <Search className="w-4 h-4 text-slate-400 absolute left-3 top-2.5" />
                    <input
                      type="text"
                      placeholder={t('Rechercher nom, numéro, opérateur...', 'Search name, number, operator...')}
                      value={contactSearch}
                      onChange={(e) => setContactSearch(e.target.value)}
                      className={`w-full pl-9 pr-3 py-1.5 rounded-xl border text-xs sm:text-sm ${isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'}`}
                    />
                  </div>
                  <select
                    value={contactGroupFilter}
                    onChange={(e) => setContactGroupFilter(e.target.value)}
                    className={`px-3 py-1.5 rounded-xl border text-xs sm:text-sm ${isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'}`}
                  >
                    <option value="Tous">{t('Tous les groupes', 'All Groups')}</option>
                    {state.groups.map((g) => (
                      <option key={g} value={g}>{g}</option>
                    ))}
                  </select>
                  <select
                    value={contactOperatorFilter}
                    onChange={(e) => setContactOperatorFilter(e.target.value)}
                    className={`px-3 py-1.5 rounded-xl border text-xs sm:text-sm ${isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'}`}
                  >
                    <option value="Tous">{t('Tous opérateurs', 'All Operators')}</option>
                    <option value="Orange">Orange CI</option>
                    <option value="MTN">MTN CI</option>
                    <option value="Moov">Moov Africa CI</option>
                  </select>
                </div>
                <button
                  onClick={() => setContactSortAsc((s) => !s)}
                  className={`px-3 py-1.5 rounded-xl border text-xs font-medium ${isDark ? 'bg-slate-800 border-slate-700' : 'bg-slate-50 border-slate-200'}`}
                >
                  {t('Tri A-Z / Z-A', 'Sort A-Z / Z-A')} ({contactSortAsc ? 'A→Z' : 'Z→A'})
                </button>
              </div>

              {/* Liste des contacts */}
              <div className={`rounded-2xl border overflow-hidden ${isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200'}`}>
                <div className="overflow-x-auto">
                  <table className="w-full text-xs sm:text-sm text-left">
                    <thead className={`${isDark ? 'bg-slate-800/80 text-slate-300' : 'bg-slate-50 text-slate-600'} border-b ${isDark ? 'border-slate-800' : 'border-slate-200'}`}>
                      <tr>
                        <th className="p-3">Nom</th>
                        <th className="p-3">Numéro</th>
                        <th className="p-3">Opérateur</th>
                        <th className="p-3">Groupe</th>
                        <th className="p-3">Consentement</th>
                        <th className="p-3 text-right">Actions</th>
                      </tr>
                    </thead>
                    <tbody className={`divide-y ${isDark ? 'divide-slate-800' : 'divide-slate-100'}`}>
                      {filteredContacts.map((c) => (
                        <tr key={c.id} className={isDark ? 'hover:bg-slate-800/40' : 'hover:bg-slate-50/70'}>
                          <td className="p-3 font-medium">{c.name}</td>
                          <td className="p-3 font-mono font-semibold text-emerald-600 dark:text-emerald-400">{c.phone}</td>
                          <td className="p-3">{c.operator}</td>
                          <td className="p-3">
                            <span className={`px-2 py-0.5 rounded-md text-xs ${isDark ? 'bg-slate-800 text-slate-300' : 'bg-slate-100 text-slate-700'}`}>
                              {c.group}
                            </span>
                          </td>
                          <td className="p-3">
                            <span className={`text-xs font-medium ${c.consent === 'Autorisé' ? 'text-emerald-600 dark:text-emerald-400' : 'text-amber-500'}`}>
                              {c.consent}
                            </span>
                          </td>
                          <td className="p-3 text-right space-x-1 whitespace-nowrap">
                            <button
                              onClick={() => {
                                setSingleRecipientPhone(c.phone);
                                setSingleRecipientName(c.name);
                                setActiveNav('single-sms');
                              }}
                              className="px-2.5 py-1 rounded-lg bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-medium"
                            >
                              SMS
                            </button>
                            <button
                              onClick={() =>
                                setState((prev) => ({
                                  ...prev,
                                  contacts: prev.contacts.filter((x) => x.id !== c.id),
                                }))
                              }
                              className="p-1.5 rounded-lg hover:bg-rose-100 dark:hover:bg-rose-950 text-rose-600"
                              title="Supprimer"
                            >
                              <Trash2 className="w-3.5 h-3.5" />
                            </button>
                          </td>
                        </tr>
                      ))}
                    </tbody>
                  </table>
                </div>
              </div>
            </section>
          )}

          {/* MODULE 5 : CRÉATION DE CAMPAGNES SMS */}
          {activeNav === 'campaign-builder' && (
            <section className="space-y-6">
              <div>
                <h1 className="text-xl sm:text-2xl font-bold">{t('Création et simulation de campagnes SMS', 'SMS Campaign Builder & Simulation')}</h1>
                <p className="text-sm text-slate-500 dark:text-slate-400">
                  {t(
                    'Variables dynamiques ({NOM}, {PRENOM}, {NUMERO}, {DATE}, {HEURE}, {GROUPE}), calcul GSM-7/Unicode, estimation du coût et simulation.',
                    'Dynamic variables, GSM-7/Unicode segment counter, cost estimator, and dry-run simulation.'
                  )}
                </p>
              </div>

              <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
                <div className={`lg:col-span-2 p-5 rounded-2xl border ${isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200'} space-y-4`}>
                  <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                      <label className="block text-xs font-semibold mb-1">{t('Nom de la campagne', 'Campaign Name')}</label>
                      <input
                        type="text"
                        value={campaignName}
                        onChange={(e) => setCampaignName(e.target.value)}
                        className={`w-full px-3 py-2 rounded-xl border text-sm ${isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'}`}
                      />
                    </div>
                    <div>
                      <label className="block text-xs font-semibold mb-1">{t('Groupe cible', 'Target Group')}</label>
                      <select
                        value={campaignGroup}
                        onChange={(e) => setCampaignGroup(e.target.value)}
                        className={`w-full px-3 py-2 rounded-xl border text-sm ${isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'}`}
                      >
                        <option value="Tous">{t('Tous les groupes', 'All Groups')}</option>
                        {state.groups.map((g) => (
                          <option key={g} value={g}>{g}</option>
                        ))}
                      </select>
                    </div>
                  </div>

                  <div className="flex flex-wrap items-center justify-between gap-3">
                    <label className="flex items-center gap-2 text-xs sm:text-sm cursor-pointer">
                      <input
                        type="checkbox"
                        checked={onlyConsented}
                        onChange={(e) => setOnlyConsented(e.target.checked)}
                        className="rounded accent-emerald-600"
                      />
                      {t('Uniquement les contacts avec consentement SMS autorisé', 'Only contacts with authorized SMS consent')}
                    </label>
                    <select
                      value={campaignSimChoice}
                      onChange={(e) => setCampaignSimChoice(e.target.value)}
                      className={`px-3 py-1.5 rounded-xl border text-xs font-semibold ${isDark ? 'bg-slate-800 border-slate-700' : 'bg-slate-50 border-slate-200'}`}
                    >
                      <option value="SIM 1">Carte SIM : SIM 1 (Orange CI)</option>
                      <option value="SIM 2">Carte SIM : SIM 2 (Moov Africa CI)</option>
                    </select>
                  </div>

                  <div>
                    <div className="flex flex-wrap items-center justify-between gap-2 mb-1.5">
                      <label className="text-xs font-semibold">{t('Message de campagne', 'Campaign Message')}</label>
                      <div className="flex flex-wrap gap-1">
                        {['{NOM}', '{PRENOM}', '{NUMERO}', '{DATE}', '{HEURE}', '{GROUPE}'].map((v) => (
                          <button
                            key={v}
                            type="button"
                            onClick={() => setCampaignMessage((m) => `${m} ${v}`)}
                            className={`px-2 py-0.5 rounded text-[11px] font-mono border ${isDark ? 'bg-slate-800 border-slate-700 hover:bg-slate-700' : 'bg-slate-100 border-slate-200 hover:bg-slate-200'}`}
                          >
                            {v}
                          </button>
                        ))}
                      </div>
                    </div>
                    <textarea
                      rows={4}
                      value={campaignMessage}
                      onChange={(e) => setCampaignMessage(e.target.value)}
                      className={`w-full p-3 rounded-xl border text-sm ${isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'}`}
                    />
                  </div>

                  <div>
                    <label className="block text-xs font-semibold mb-1">
                      {t('Numéros exclus de cet envoi (un par ligne ou virgule)', 'Excluded Numbers')}
                    </label>
                    <input
                      type="text"
                      placeholder="+2250700000000, +2250100000000"
                      value={excludedPhonesText}
                      onChange={(e) => setExcludedPhonesText(e.target.value)}
                      className={`w-full px-3 py-2 rounded-xl border text-xs font-mono ${isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'}`}
                    />
                  </div>

                  <div className="flex flex-wrap gap-3 pt-2">
                    <button
                      type="button"
                      onClick={handleSimulateCampaign}
                      className={`px-4 py-2.5 rounded-xl border text-xs sm:text-sm font-semibold ${isDark ? 'bg-slate-800 border-slate-700 hover:bg-slate-700' : 'bg-slate-100 border-slate-200 hover:bg-slate-200'}`}
                    >
                      {t('Lancer une simulation', 'Run Simulation')}
                    </button>
                    <button
                      type="button"
                      onClick={handleStartCampaignQueue}
                      className="px-5 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs sm:text-sm font-semibold flex items-center gap-2 shadow-sm"
                    >
                      <Play className="w-4 h-4" />
                      {t('Confirmer et lancer la campagne', 'Confirm & Launch Campaign')}
                    </button>
                  </div>
                </div>

                {/* Panneau récapitulatif & simulation */}
                <div className={`p-5 rounded-2xl border ${isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200'} space-y-4`}>
                  <h2 className="font-semibold text-base">{t('Résumé & Estimation', 'Summary & Estimate')}</h2>
                  <div className="space-y-2 text-xs sm:text-sm">
                    <div className="flex justify-between">
                      <span className="text-slate-500">Destinataires éligibles :</span>
                      <span className="font-bold text-emerald-600 dark:text-emerald-400">{eligibleCampaignRecipients.length}</span>
                    </div>
                    <div className="flex justify-between">
                      <span className="text-slate-500">Encodage détecté :</span>
                      <span className="font-semibold">{campaignAnalysis.encoding}</span>
                    </div>
                    <div className="flex justify-between">
                      <span className="text-slate-500">Caractères / Segments :</span>
                      <span className="font-semibold">
                        {campaignAnalysis.chars} car. / {campaignAnalysis.segments} seg.
                      </span>
                    </div>
                    <div className="flex justify-between">
                      <span className="text-slate-500">Coût estimé (indicatif) :</span>
                      <span className="font-bold">
                        {eligibleCampaignRecipients.length * campaignAnalysis.segments * 25} XOF
                      </span>
                    </div>
                  </div>

                  {campaignAnalysis.encoding.startsWith('Unicode') && (
                    <div className="p-3 rounded-xl bg-amber-500/15 border border-amber-500/30 text-xs text-amber-600 dark:text-amber-400">
                      {t(
                        'Caractères spéciaux ou emojis détectés : limite réduite à 70 caractères (1er segment Unicode) ou 67 (segments suivants).',
                        'Unicode/emoji detected: 70 chars (first segment) / 67 chars (multipart).'
                      )}
                    </div>
                  )}

                  {simulationReport && (
                    <div className={`p-3.5 rounded-xl border text-xs space-y-1.5 ${isDark ? 'bg-slate-800/70 border-slate-700' : 'bg-slate-50 border-slate-200'}`}>
                      <div className="font-bold text-emerald-600 dark:text-emerald-400">Résultat de simulation</div>
                      <div>Cibles : {simulationReport.count} • Segments totaux : {simulationReport.totalSegments}</div>
                      <div>Coût estimé : {simulationReport.estimatedCost} XOF • {simulationReport.sim}</div>
                      <div className="pt-1 border-t border-slate-200 dark:border-slate-700 italic">
                        Aperçu : "{simulationReport.samplePreview}"
                      </div>
                    </div>
                  )}
                </div>
              </div>
            </section>
          )}

          {/* MODULE 6 : ENVOI INDIVIDUEL */}
          {activeNav === 'single-sms' && (
            <section className="space-y-6">
              <div>
                <h1 className="text-xl sm:text-2xl font-bold">{t('Envoi de SMS individuel', 'Single SMS Sender')}</h1>
                <p className="text-sm text-slate-500 dark:text-slate-400">
                  {t(
                    'Sélection rapide des lignes +2250747005119 ou +2250142675058, choix du contact, sélection de la carte SIM, aperçu et journalisation.',
                    'Quick selection for +2250747005119 or +2250142675058, contact picker, SIM selector, preview & log.'
                  )}
                </p>
              </div>

              <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
                <div className={`p-5 rounded-2xl border ${isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200'} space-y-4`}>
                  {/* Raccourcis numéros principaux */}
                  <div>
                    <label className="block text-xs font-semibold mb-1.5">
                      {t('Raccourcis numéros principaux', 'Primary Number Shortcuts')}
                    </label>
                    <div className="flex flex-wrap gap-2">
                      <button
                        type="button"
                        onClick={() => {
                          setSingleRecipientPhone('+2250747005119');
                          setSingleRecipientName('Kouassi Konan');
                        }}
                        className="px-3 py-1.5 rounded-xl bg-emerald-600/15 text-emerald-600 dark:text-emerald-400 border border-emerald-500/30 text-xs font-mono font-semibold"
                      >
                        +2250747005119
                      </button>
                      <button
                        type="button"
                        onClick={() => {
                          setSingleRecipientPhone('+2250142675058');
                          setSingleRecipientName('Diabaté Aminata');
                        }}
                        className="px-3 py-1.5 rounded-xl bg-sky-600/15 text-sky-600 dark:text-sky-400 border border-sky-500/30 text-xs font-mono font-semibold"
                      >
                        +2250142675058
                      </button>
                    </div>
                  </div>

                  <div className="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                      <label className="block text-xs font-semibold mb-1">{t('Numéro destinataire', 'Recipient Phone')}</label>
                      <input
                        type="text"
                        value={singleRecipientPhone}
                        onChange={(e) => setSingleRecipientPhone(e.target.value)}
                        className={`w-full px-3 py-2 rounded-xl border text-sm font-mono ${isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'}`}
                      />
                    </div>
                    <div>
                      <label className="block text-xs font-semibold mb-1">{t('Prénom / Nom ({PRENOM})', 'Name ({PRENOM})')}</label>
                      <input
                        type="text"
                        value={singleRecipientName}
                        onChange={(e) => setSingleRecipientName(e.target.value)}
                        className={`w-full px-3 py-2 rounded-xl border text-sm ${isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'}`}
                      />
                    </div>
                  </div>

                  <div>
                    <label className="block text-xs font-semibold mb-1">{t('Carte SIM d’envoi', 'Sending SIM Card')}</label>
                    <select
                      value={singleSimChoice}
                      onChange={(e) => setSingleSimChoice(e.target.value)}
                      className={`w-full px-3 py-2 rounded-xl border text-sm ${isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'}`}
                    >
                      <option value="SIM 1">SIM 1 — Orange CI (+2250747005119)</option>
                      <option value="SIM 2">SIM 2 — Moov Africa CI (+2250142675058)</option>
                    </select>
                  </div>

                  <div>
                    <label className="block text-xs font-semibold mb-1">{t('Message', 'Message')}</label>
                    <textarea
                      rows={4}
                      value={singleMessage}
                      onChange={(e) => setSingleMessage(e.target.value)}
                      className={`w-full p-3 rounded-xl border text-sm ${isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'}`}
                    />
                    <div className="flex justify-between text-xs text-slate-500 mt-1">
                      <span>{singleAnalysis.encoding}</span>
                      <span>
                        {singleAnalysis.chars} {t('caractères', 'chars')} • {singleAnalysis.segments} {t('segment(s)', 'segment(s)')}
                      </span>
                    </div>
                  </div>

                  <button
                    type="button"
                    onClick={() => setConfirmSingleModal(true)}
                    className="w-full py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-semibold flex items-center justify-center gap-2 shadow-sm"
                  >
                    <Send className="w-4 h-4" />
                    {t('Envoyer le SMS (avec confirmation)', 'Send SMS (with confirmation)')}
                  </button>
                </div>

                {/* Aperçu & confirmation */}
                <div className={`p-5 rounded-2xl border ${isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200'} space-y-4`}>
                  <h2 className="font-semibold text-base">{t('Aperçu du message', 'Message Preview')}</h2>
                  <div className={`p-4 rounded-2xl border text-sm space-y-2 ${isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'}`}>
                    <div className="text-xs text-slate-400">
                      {t('Vers', 'To')} : <span className="font-mono font-semibold text-emerald-600 dark:text-emerald-400">{singleRecipientPhone}</span> • {singleSimChoice}
                    </div>
                    <p className="whitespace-pre-wrap">{singlePreview}</p>
                  </div>

                  {confirmSingleModal && (
                    <div className="p-4 rounded-xl border border-amber-500/40 bg-amber-500/10 space-y-3">
                      <div className="font-semibold text-sm text-amber-600 dark:text-amber-400">
                        {t('Confirmer l’envoi immédiat de ce SMS ?', 'Confirm immediate sending of this SMS?')}
                      </div>
                      <p className="text-xs">
                        {t('Destinataire', 'Recipient')} : <strong>{singleRecipientPhone}</strong> ({singleSimChoice})
                      </p>
                      <div className="flex gap-2">
                        <button
                          onClick={executeSingleSmsSend}
                          className="px-4 py-1.5 rounded-lg bg-emerald-600 text-white text-xs font-semibold"
                        >
                          {t('Confirmer l’envoi', 'Confirm Send')}
                        </button>
                        <button
                          onClick={() => setConfirmSingleModal(false)}
                          className={`px-4 py-1.5 rounded-lg border text-xs font-medium ${isDark ? 'bg-slate-800 border-slate-700' : 'bg-white border-slate-200'}`}
                        >
                          {t('Annuler', 'Cancel')}
                        </button>
                      </div>
                    </div>
                  )}
                </div>
              </div>
            </section>
          )}

          {/* MODULE 7 : ENVOI GROUPÉ */}
          {activeNav === 'bulk-sms' && (
            <section className="space-y-6">
              <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                <div>
                  <h1 className="text-xl sm:text-2xl font-bold">{t('File d’envoi groupé et suivi temps réel', 'Bulk SMS Queue & Real-Time Monitor')}</h1>
                  <p className="text-sm text-slate-500 dark:text-slate-400">
                    {t(
                      'Chaque destinataire reçoit un SMS individuel. Aucun basculement silencieux de SIM ni double envoi automatique sur statut incertain.',
                      'Each recipient gets an individual SMS. No silent SIM switching or automatic duplicate retry on uncertain status.'
                    )}
                  </p>
                </div>
                <div className="flex gap-2">
                  <button
                    onClick={() => setCampaignRunning((r) => !r)}
                    className="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs sm:text-sm font-semibold flex items-center gap-1.5"
                  >
                    {campaignRunning ? <Pause className="w-4 h-4" /> : <Play className="w-4 h-4" />}
                    {campaignRunning ? t('Pause file', 'Pause Queue') : t('Démarrer / Reprendre', 'Start / Resume')}
                  </button>
                  <button
                    onClick={() => setActiveNav('campaign-builder')}
                    className={`px-3.5 py-2 rounded-xl border text-xs sm:text-sm font-medium ${isDark ? 'bg-slate-800 border-slate-700' : 'bg-white border-slate-200'}`}
                  >
                    {t('Nouvelle campagne', 'New Campaign')}
                  </button>
                </div>
              </div>

              <div className={`rounded-2xl border overflow-hidden ${isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200'}`}>
                <div className="overflow-x-auto">
                  <table className="w-full text-xs sm:text-sm text-left">
                    <thead className={`${isDark ? 'bg-slate-800/80 text-slate-300' : 'bg-slate-50 text-slate-600'} border-b ${isDark ? 'border-slate-800' : 'border-slate-200'}`}>
                      <tr>
                        <th className="p-3">Destinataire</th>
                        <th className="p-3">Numéro</th>
                        <th className="p-3">SIM</th>
                        <th className="p-3">Statut</th>
                        <th className="p-3">Observation / Motif</th>
                        <th className="p-3 text-right">Action</th>
                      </tr>
                    </thead>
                    <tbody className={`divide-y ${isDark ? 'divide-slate-800' : 'divide-slate-100'}`}>
                      {campaignQueue.map((item) => (
                        <tr key={item.id}>
                          <td className="p-3 font-medium">{item.name}</td>
                          <td className="p-3 font-mono">{item.phone}</td>
                          <td className="p-3">{item.simSlot}</td>
                          <td className="p-3">
                            <StatusBadge status={item.status} />
                          </td>
                          <td className="p-3 text-xs text-slate-500 dark:text-slate-400">{item.reason || '—'}</td>
                          <td className="p-3 text-right">
                            {item.status === 'Échec' && (
                              <button
                                onClick={() => handleManualRetryItem(item.id)}
                                className="px-2.5 py-1 rounded-lg bg-amber-500 text-slate-950 text-xs font-semibold flex items-center gap-1 ml-auto"
                              >
                                <RotateCcw className="w-3 h-3" />
                                {t('Réessayer', 'Retry')}
                              </button>
                            )}
                          </td>
                        </tr>
                      ))}
                      {campaignQueue.length === 0 && (
                        <tr>
                          <td colSpan={6} className="p-8 text-center text-slate-400">
                            {t('Aucune campagne active dans la file d’attente.', 'No active campaign items in queue.')}
                          </td>
                        </tr>
                      )}
                    </tbody>
                  </table>
                </div>
              </div>
            </section>
          )}

          {/* MODULE 8 : CONNEXION GOOGLE MESSAGES & ANDROID COMPAGNON */}
          {activeNav === 'google-messages' && (
            <section className="space-y-6">
              <div>
                <h1 className="text-xl sm:text-2xl font-bold">{t('Connexion Google Messages & Application Android', 'Google Messages & Android Companion')}</h1>
                <p className="text-sm text-slate-500 dark:text-slate-400">
                  {t(
                    'Mode A : Association QR Google Messages Web (sans stockage de mot de passe Google). Mode B : Service SMS Android natif via liaison locale sécurisée.',
                    'Mode A: Google Messages Web QR pairing (no Google password stored). Mode B: Native Android SMS service via secure local link.'
                  )}
                </p>
              </div>

              <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
                {/* Mode A : Google Messages Web */}
                <div className={`p-5 rounded-2xl border ${isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200'} space-y-4`}>
                  <div className="flex items-center justify-between">
                    <h2 className="font-semibold text-base flex items-center gap-2">
                      <QrCode className="w-5 h-5 text-sky-500" />
                      Mode A — Google Messages Web
                    </h2>
                    <StatusBadge status={state.connections.googleMessagesConnected ? 'Connecté' : 'À vérifier'} />
                  </div>
                  <p className="text-xs text-slate-500 dark:text-slate-400">
                    {t(
                      'Associez votre appareil via QR code officiel dans votre navigateur ou fenêtre intégrée. Aucun mot de passe Google n’est jamais demandé ni enregistré.',
                      'Pair via official QR code. Google passwords are never requested or stored.'
                    )}
                  </p>
                  <div className={`p-4 rounded-xl border flex items-center justify-center ${isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'}`}>
                    <div className="text-center space-y-2">
                      <QrCode className="w-24 h-24 mx-auto text-slate-700 dark:text-slate-300" />
                      <div className="text-xs font-mono text-slate-500">QR SESSION : SSM-GM-225-PAIR</div>
                    </div>
                  </div>
                  <div className="flex flex-wrap gap-2">
                    <button
                      onClick={() => {
                        setState((prev) => ({
                          ...prev,
                          connections: {
                            ...prev.connections,
                            googleMessagesConnected: true,
                            googleMessagesPairedAt: new Date().toLocaleString('fr-FR'),
                          },
                        }));
                        notify('Session Google Messages Web vérifiée et active.');
                      }}
                      className="px-4 py-2 rounded-xl bg-sky-600 hover:bg-sky-700 text-white text-xs font-semibold"
                    >
                      {t('Vérifier / Associer la session', 'Verify / Pair Session')}
                    </button>
                    {state.connections.googleMessagesConnected && (
                      <button
                        onClick={() => {
                          setState((prev) => ({
                            ...prev,
                            connections: { ...prev.connections, googleMessagesConnected: false },
                          }));
                          notify('Session Google Messages déconnectée.', 'warning');
                        }}
                        className={`px-3.5 py-2 rounded-xl border text-xs font-medium ${isDark ? 'bg-slate-800 border-slate-700' : 'bg-slate-50 border-slate-200'}`}
                      >
                        {t('Déconnecter', 'Disconnect')}
                      </button>
                    )}
                  </div>
                </div>

                {/* Mode B : Connexion Android Compagnon */}
                <div className={`p-5 rounded-2xl border ${isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200'} space-y-4`}>
                  <div className="flex items-center justify-between">
                    <h2 className="font-semibold text-base flex items-center gap-2">
                      <Smartphone className="w-5 h-5 text-emerald-600" />
                      Mode B — Application Android Compagnon
                    </h2>
                    <StatusBadge status={state.connections.androidConnected ? 'Connecté' : 'Échec'} />
                  </div>
                  <p className="text-xs text-slate-500 dark:text-slate-400">
                    {t(
                      'Utilise les fonctionnalités SMS autorisées du système Android (liaison USB / Wi-Fi local authentifiée). Distinct de Google Messages Web.',
                      'Uses authorized Android SMS system features over authenticated local Wi-Fi/USB. Distinct from Google Messages Web.'
                    )}
                  </p>
                  <div className={`p-3.5 rounded-xl border text-xs space-y-1.5 ${isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'}`}>
                    <div><strong>Appareil :</strong> {state.connections.deviceName}</div>
                    <div><strong>Canal :</strong> {state.connections.androidMethod}</div>
                    <div><strong>Batterie :</strong> {state.connections.batteryLevel}</div>
                  </div>
                  <div className="flex flex-wrap gap-2">
                    <button
                      onClick={() => {
                        setState((prev) => ({
                          ...prev,
                          connections: { ...prev.connections, androidConnected: true, androidMethod: 'USB + Authentification Jeton Local' },
                        }));
                        notify('Téléphone Android connecté et authentifié.');
                      }}
                      className="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold flex items-center gap-1.5"
                    >
                      <Usb className="w-3.5 h-3.5" />
                      {t('Connecter via USB / Wi-Fi', 'Connect via USB / Wi-Fi')}
                    </button>
                    <button
                      onClick={() => {
                        setState((prev) => ({
                          ...prev,
                          connections: { ...prev.connections, androidConnected: false },
                        }));
                        notify('Téléphone Android déconnecté.', 'warning');
                      }}
                      className={`px-3.5 py-2 rounded-xl border text-xs font-medium ${isDark ? 'bg-slate-800 border-slate-700' : 'bg-slate-50 border-slate-200'}`}
                    >
                      {t('Simuler déconnexion', 'Simulate Disconnect')}
                    </button>
                  </div>
                </div>
              </div>
            </section>
          )}

          {/* MODULE 9 : GESTION DES CARTES SIM */}
          {activeNav === 'sim-manager' && (
            <section className="space-y-6">
              <div>
                <h1 className="text-xl sm:text-2xl font-bold">{t('Gestion des cartes SIM et opérateurs', 'SIM Card & Carrier Management')}</h1>
                <p className="text-sm text-slate-500 dark:text-slate-400">
                  {t(
                    'Sélection explicite de la carte SIM d’envoi. Aucun changement silencieux ni basculement automatique en cas d’indisponibilité.',
                    'Explicit sending SIM selection. Never silently switches SIM or auto-falls back when unavailable.'
                  )}
                </p>
              </div>

              <div className={`p-5 rounded-2xl border ${isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200'} space-y-4`}>
                <label className="block text-xs font-bold uppercase tracking-wider text-emerald-600 dark:text-emerald-400">
                  CHOISIR LA CARTE SIM D’ENVOI
                </label>
                <div className="flex flex-col sm:flex-row sm:items-center gap-3">
                  <select
                    value={state.simConfig.selectedMode}
                    onChange={(e) => {
                      const val = e.target.value;
                      setState((prev) => ({
                        ...prev,
                        simConfig: { ...prev.simConfig, selectedMode: val },
                      }));
                      addAudit(`Sélection SIM mise à jour : ${val}.`);
                      notify(`Mode SIM défini sur : ${val}`);
                    }}
                    className={`px-4 py-2.5 rounded-xl border text-sm font-semibold ${isDark ? 'bg-slate-950 border-slate-700' : 'bg-slate-50 border-slate-300'}`}
                  >
                    <option value="SIM 1">SIM 1</option>
                    <option value="SIM 2">SIM 2</option>
                    <option value="SIM par défaut">SIM par défaut</option>
                    <option value="Demander confirmation avant chaque campagne">
                      Demander confirmation avant chaque campagne
                    </option>
                  </select>
                </div>
              </div>

              <div className="grid grid-cols-1 md:grid-cols-2 gap-5">
                {state.simConfig.sims.map((sim) => (
                  <div
                    key={sim.slot}
                    className={`p-5 rounded-2xl border ${isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200'} space-y-3`}
                  >
                    <div className="flex items-center justify-between">
                      <span className="font-bold text-base">{sim.slot} — {sim.operator}</span>
                      <StatusBadge status={sim.smsAvailable ? 'Valide' : 'Échec'} />
                    </div>
                    <div className="text-xs sm:text-sm space-y-1">
                      <div><span className="text-slate-400">Numéro :</span> <span className="font-mono font-semibold">{sim.number}</span></div>
                      <div><span className="text-slate-400">Type :</span> {sim.type}</div>
                      <div><span className="text-slate-400">Service SMS :</span> {sim.smsAvailable ? 'Disponible' : 'Indisponible'}</div>
                      <div><span className="text-slate-400">Tarif indicatif :</span> {sim.rateXof} XOF / segment</div>
                    </div>
                  </div>
                ))}
              </div>
            </section>
          )}

          {/* MODULE 10 : HISTORIQUE DES ENVOIS */}
          {activeNav === 'history' && (
            <section className="space-y-6">
              <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                <div>
                  <h1 className="text-xl sm:text-2xl font-bold">{t('Historique et rapports d’envoi', 'Sending History & Reports')}</h1>
                  <p className="text-sm text-slate-500 dark:text-slate-400">
                    {t(
                      'Distinction stricte entre Accepté par le téléphone, Transmis au réseau, Confirmé livré et Échec.',
                      'Strict distinction between Accepted by phone, Transmitted to network, Confirmed delivered, and Failed.'
                    )}
                  </p>
                </div>
                <button
                  onClick={() => {
                    const rows = [
                      ['Date', 'Campagne', 'Destinataire', 'SIM', 'Statut', 'Segments', 'Message'],
                      ...filteredHistory.map((h) => [
                        h.timestamp,
                        h.campaignName,
                        h.recipient,
                        h.simUsed,
                        h.status,
                        h.segments,
                        h.message,
                      ]),
                    ];
                    const csv = rows.map((r) => r.map((v) => `"${String(v || '').replace(/"/g, '""')}"`).join(';')).join('\n');
                    const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
                    const url = URL.createObjectURL(blob);
                    const a = document.createElement('a');
                    a.href = url;
                    a.download = 'rapport_historique_sms.csv';
                    a.click();
                    URL.revokeObjectURL(url);
                    notify('Rapport CSV exporté.');
                  }}
                  className="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs sm:text-sm font-semibold flex items-center gap-1.5 self-start"
                >
                  <Download className="w-4 h-4" />
                  {t('Exporter rapport CSV', 'Export CSV Report')}
                </button>
              </div>

              <div className={`p-4 rounded-2xl border ${isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200'} flex flex-wrap gap-3`}>
                <input
                  type="text"
                  placeholder={t('Filtrer par numéro, campagne, message...', 'Filter by number, campaign, message...')}
                  value={historySearch}
                  onChange={(e) => setHistorySearch(e.target.value)}
                  className={`px-3 py-1.5 rounded-xl border text-xs sm:text-sm flex-1 min-w-[200px] ${isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'}`}
                />
                <select
                  value={historyStatusFilter}
                  onChange={(e) => setHistoryStatusFilter(e.target.value)}
                  className={`px-3 py-1.5 rounded-xl border text-xs sm:text-sm ${isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'}`}
                >
                  <option value="Tous">{t('Tous les statuts', 'All Statuses')}</option>
                  <option value="Confirmé livré">Confirmé livré</option>
                  <option value="Transmis au réseau">Transmis au réseau</option>
                  <option value="Accepté par le téléphone">Accepté par le téléphone</option>
                  <option value="Échec">Échec</option>
                </select>
              </div>

              <div className={`rounded-2xl border overflow-hidden ${isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200'}`}>
                <div className="overflow-x-auto">
                  <table className="w-full text-xs sm:text-sm text-left">
                    <thead className={`${isDark ? 'bg-slate-800/80 text-slate-300' : 'bg-slate-50 text-slate-600'} border-b ${isDark ? 'border-slate-800' : 'border-slate-200'}`}>
                      <tr>
                        <th className="p-3">Date / Heure</th>
                        <th className="p-3">Campagne</th>
                        <th className="p-3">Destinataire</th>
                        <th className="p-3">SIM</th>
                        <th className="p-3">Statut</th>
                        <th className="p-3">Message</th>
                      </tr>
                    </thead>
                    <tbody className={`divide-y ${isDark ? 'divide-slate-800' : 'divide-slate-100'}`}>
                      {filteredHistory.map((h) => (
                        <tr key={h.id}>
                          <td className="p-3 whitespace-nowrap text-xs text-slate-500">{h.timestamp}</td>
                          <td className="p-3 font-medium">{h.campaignName}</td>
                          <td className="p-3 font-mono">{h.recipient}</td>
                          <td className="p-3 text-xs">{h.simUsed}</td>
                          <td className="p-3"><StatusBadge status={h.status} /></td>
                          <td className="p-3 max-w-xs truncate">{h.message}</td>
                        </tr>
                      ))}
                    </tbody>
                  </table>
                </div>
              </div>
            </section>
          )}

          {/* MODULE 11 : MODÈLES DE MESSAGES */}
          {activeNav === 'templates' && (
            <section className="space-y-6">
              <div>
                <h1 className="text-xl sm:text-2xl font-bold">{t('Bibliothèque de modèles de messages', 'Message Templates Library')}</h1>
                <p className="text-sm text-slate-500 dark:text-slate-400">
                  {t(
                    'Variables disponibles : {NOM}, {PRENOM}, {NUMERO}, {DATE}, {HEURE}, {GROUPE}.',
                    'Available variables: {NOM}, {PRENOM}, {NUMERO}, {DATE}, {HEURE}, {GROUPE}.'
                  )}
                </p>
              </div>

              <div className={`p-5 rounded-2xl border ${isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200'} space-y-3`}>
                <div className="grid grid-cols-1 sm:grid-cols-2 gap-3">
                  <input
                    type="text"
                    placeholder={t('Titre du modèle', 'Template Title')}
                    value={newTemplate.title}
                    onChange={(e) => setNewTemplate({ ...newTemplate, title: e.target.value })}
                    className={`px-3 py-2 rounded-xl border text-sm ${isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'}`}
                  />
                  <input
                    type="text"
                    placeholder={t('Catégorie', 'Category')}
                    value={newTemplate.category}
                    onChange={(e) => setNewTemplate({ ...newTemplate, category: e.target.value })}
                    className={`px-3 py-2 rounded-xl border text-sm ${isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'}`}
                  />
                </div>
                <textarea
                  rows={3}
                  value={newTemplate.body}
                  onChange={(e) => setNewTemplate({ ...newTemplate, body: e.target.value })}
                  className={`w-full p-3 rounded-xl border text-sm ${isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'}`}
                />
                <button
                  onClick={() => {
                    if (!newTemplate.title.trim() || !newTemplate.body.trim()) {
                      notify('Titre et message requis.', 'warning');
                      return;
                    }
                    setState((prev) => ({
                      ...prev,
                      templates: [{ id: `tpl-${Date.now()}`, ...newTemplate }, ...prev.templates],
                    }));
                    setNewTemplate({ title: '', category: 'Clients', body: '' });
                    notify('Modèle sauvegardé.');
                  }}
                  className="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs sm:text-sm font-semibold"
                >
                  {t('Enregistrer le modèle', 'Save Template')}
                </button>
              </div>

              <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
                {state.templates.map((tpl) => {
                  const seg = analyzeSmsSegments(tpl.body);
                  return (
                    <div
                      key={tpl.id}
                      className={`p-4 rounded-2xl border ${isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200'} space-y-2.5`}
                    >
                      <div className="flex items-center justify-between">
                        <span className="font-semibold text-sm">{tpl.title}</span>
                        <span className="text-[11px] px-2 py-0.5 rounded bg-emerald-500/15 text-emerald-600 dark:text-emerald-400">
                          {seg.encoding} • {seg.segments} seg.
                        </span>
                      </div>
                      <p className="text-xs sm:text-sm text-slate-600 dark:text-slate-300">{tpl.body}</p>
                      <div className="flex gap-2 pt-1">
                        <button
                          onClick={() => {
                            setCampaignMessage(tpl.body);
                            setActiveNav('campaign-builder');
                            notify('Modèle chargé dans le créateur de campagne.');
                          }}
                          className="px-3 py-1 rounded-lg bg-emerald-600 text-white text-xs font-medium"
                        >
                          {t('Utiliser en campagne', 'Use in Campaign')}
                        </button>
                        <button
                          onClick={() => {
                            setSingleMessage(tpl.body);
                            setActiveNav('single-sms');
                            notify('Modèle chargé pour envoi individuel.');
                          }}
                          className={`px-3 py-1 rounded-lg border text-xs ${isDark ? 'bg-slate-800 border-slate-700' : 'bg-slate-50 border-slate-200'}`}
                        >
                          {t('SMS individuel', 'Single SMS')}
                        </button>
                      </div>
                    </div>
                  );
                })}
              </div>
            </section>
          )}

          {/* MODULE 12 : PARAMÈTRES AVANCÉS */}
          {activeNav === 'settings' && (
            <section className="space-y-6">
              <div>
                <h1 className="text-xl sm:text-2xl font-bold">{t('Paramètres avancés', 'Advanced Settings')}</h1>
                <p className="text-sm text-slate-500 dark:text-slate-400">
                  {t(
                    'Pays par défaut, indicatif téléphonique, répertoires, intervalle d’envoi, langue et thème.',
                    'Default country, dial code, directories, campaign throttle, language, and theme.'
                  )}
                </p>
              </div>

              <div className={`p-5 rounded-2xl border ${isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200'} grid grid-cols-1 sm:grid-cols-2 gap-4 text-sm`}>
                <div>
                  <label className="block text-xs font-semibold mb-1">Pays par défaut</label>
                  <input
                    type="text"
                    value={state.settings.defaultCountry}
                    onChange={(e) =>
                      setState((prev) => ({ ...prev, settings: { ...prev.settings, defaultCountry: e.target.value } }))
                    }
                    className={`w-full px-3 py-2 rounded-xl border ${isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'}`}
                  />
                </div>
                <div>
                  <label className="block text-xs font-semibold mb-1">Indicatif international par défaut</label>
                  <input
                    type="text"
                    value={state.settings.dialCode}
                    onChange={(e) =>
                      setState((prev) => ({ ...prev, settings: { ...prev.settings, dialCode: e.target.value } }))
                    }
                    className={`w-full px-3 py-2 rounded-xl border font-mono ${isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'}`}
                  />
                </div>
                <div>
                  <label className="block text-xs font-semibold mb-1">Intervalle entre SMS groupés (secondes)</label>
                  <input
                    type="number"
                    min={1}
                    max={60}
                    value={state.settings.campaignIntervalSec}
                    onChange={(e) =>
                      setState((prev) => ({
                        ...prev,
                        settings: { ...prev.settings, campaignIntervalSec: Number(e.target.value) || 2 },
                      }))
                    }
                    className={`w-full px-3 py-2 rounded-xl border ${isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'}`}
                  />
                </div>
                <div>
                  <label className="block text-xs font-semibold mb-1">Méthode d’envoi</label>
                  <select
                    value={state.settings.sendingMethod}
                    onChange={(e) =>
                      setState((prev) => ({ ...prev, settings: { ...prev.settings, sendingMethod: e.target.value } }))
                    }
                    className={`w-full px-3 py-2 rounded-xl border ${isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'}`}
                  >
                    <option value="Android Companion SMS">Android Companion SMS</option>
                    <option value="Google Messages Web">Google Messages Web</option>
                  </select>
                </div>
                <div>
                  <label className="block text-xs font-semibold mb-1">Répertoire de stockage</label>
                  <input
                    type="text"
                    value={state.settings.storageDir}
                    onChange={(e) =>
                      setState((prev) => ({ ...prev, settings: { ...prev.settings, storageDir: e.target.value } }))
                    }
                    className={`w-full px-3 py-2 rounded-xl border font-mono text-xs ${isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'}`}
                  />
                </div>
                <div>
                  <label className="block text-xs font-semibold mb-1">Dossier de sauvegarde</label>
                  <input
                    type="text"
                    value={state.settings.backupDir}
                    onChange={(e) =>
                      setState((prev) => ({ ...prev, settings: { ...prev.settings, backupDir: e.target.value } }))
                    }
                    className={`w-full px-3 py-2 rounded-xl border font-mono text-xs ${isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'}`}
                  />
                </div>
              </div>
            </section>
          )}

          {/* MODULE 13 : SAUVEGARDE, RESTAURATION & SÉCURITÉ */}
          {activeNav === 'backup' && (
            <section className="space-y-6">
              <div>
                <h1 className="text-xl sm:text-2xl font-bold">{t('Sauvegarde, restauration et sécurité', 'Backup, Restore & Security')}</h1>
                <p className="text-sm text-slate-500 dark:text-slate-400">
                  {t(
                    'Sauvegarde locale JSON, liste d’opposition (désinscription), journal d’audit et suppression sécurisée.',
                    'Local JSON backup, opt-out list, audit log, and secure data wipe.'
                  )}
                </p>
              </div>

              <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
                <div className={`p-5 rounded-2xl border ${isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200'} space-y-3`}>
                  <h2 className="font-semibold text-base flex items-center gap-2">
                    <DatabaseBackup className="w-4 h-4 text-emerald-600" />
                    {t('Export / Restauration complète', 'Full Export / Restore')}
                  </h2>
                  <button
                    onClick={() => {
                      const json = JSON.stringify(state, null, 2);
                      const blob = new Blob([json], { type: 'application/json' });
                      const url = URL.createObjectURL(blob);
                      const a = document.createElement('a');
                      a.href = url;
                      a.download = 'smart_sms_manager_backup.json';
                      a.click();
                      URL.revokeObjectURL(url);
                      notify('Sauvegarde JSON exportée.');
                    }}
                    className="px-4 py-2 rounded-xl bg-emerald-600 text-white text-xs font-semibold flex items-center gap-1.5"
                  >
                    <Download className="w-4 h-4" />
                    {t('Télécharger sauvegarde JSON', 'Download JSON Backup')}
                  </button>
                  <textarea
                    rows={4}
                    placeholder={t('Coller ici un JSON de sauvegarde pour restaurer...', 'Paste backup JSON here to restore...')}
                    value={backupJsonInput}
                    onChange={(e) => setBackupJsonInput(e.target.value)}
                    className={`w-full p-2.5 rounded-xl border text-xs font-mono ${isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'}`}
                  />
                  <button
                    onClick={() => {
                      try {
                        const parsed = JSON.parse(backupJsonInput);
                        setState({ ...INITIAL_STATE, ...parsed });
                        setBackupJsonInput('');
                        notify('Données restaurées avec succès.');
                      } catch {
                        notify('JSON invalide.', 'error');
                      }
                    }}
                    className={`px-4 py-2 rounded-xl border text-xs font-semibold ${isDark ? 'bg-slate-800 border-slate-700' : 'bg-slate-100 border-slate-200'}`}
                  >
                    {t('Restaurer depuis JSON', 'Restore from JSON')}
                  </button>
                </div>

                {/* Liste d'opposition & suppression */}
                <div className={`p-5 rounded-2xl border ${isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200'} space-y-4`}>
                  <h2 className="font-semibold text-base flex items-center gap-2">
                    <UserMinus className="w-4 h-4 text-amber-500" />
                    {t('Liste d’opposition (Désinscription STOP)', 'Opt-Out / Unsubscribe List')}
                  </h2>
                  <div className="flex gap-2">
                    <input
                      type="text"
                      placeholder="+2250700000000"
                      value={newOptOutPhone}
                      onChange={(e) => setNewOptOutPhone(e.target.value)}
                      className={`flex-1 px-3 py-1.5 rounded-xl border text-xs font-mono ${isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'}`}
                    />
                    <button
                      onClick={() => {
                        const norm = normalizeAndValidatePhone(newOptOutPhone, 'CI', '+225').normalized;
                        if (!norm) {
                          notify('Numéro invalide.', 'error');
                          return;
                        }
                        setState((prev) => ({
                          ...prev,
                          optOutList: Array.from(new Set([...prev.optOutList, norm])),
                        }));
                        setNewOptOutPhone('');
                        notify(`${norm} ajouté à la liste d’opposition.`);
                      }}
                      className="px-3 py-1.5 rounded-xl bg-amber-500 text-slate-950 text-xs font-semibold"
                    >
                      {t('Bloquer (STOP)', 'Add STOP')}
                    </button>
                  </div>
                  <div className="flex flex-wrap gap-1.5">
                    {state.optOutList.map((p) => (
                      <span key={p} className="px-2.5 py-1 rounded-lg bg-rose-500/15 text-rose-600 dark:text-rose-400 text-xs font-mono">
                        {p}
                      </span>
                    ))}
                  </div>

                  <div className="pt-3 border-t border-slate-200 dark:border-slate-800 space-y-2">
                    <div className="text-xs font-semibold text-rose-600">
                      {t('Réinitialisation définitive (tapez SUPPRIMER)', 'Permanent Wipe (type SUPPRIMER)')}
                    </div>
                    <div className="flex gap-2">
                      <input
                        type="text"
                        value={confirmWipeText}
                        onChange={(e) => setConfirmWipeText(e.target.value)}
                        className={`px-3 py-1.5 rounded-xl border text-xs ${isDark ? 'bg-slate-950 border-slate-800' : 'bg-slate-50 border-slate-200'}`}
                      />
                      <button
                        onClick={() => {
                          if (confirmWipeText === 'SUPPRIMER') {
                            localStorage.removeItem(STORAGE_KEY);
                            setState(INITIAL_STATE);
                            setConfirmWipeText('');
                            notify('Application réinitialisée aux valeurs par défaut.', 'warning');
                          } else {
                            notify('Tapez exactement SUPPRIMER pour confirmer.', 'error');
                          }
                        }}
                        className="px-3 py-1.5 rounded-xl bg-rose-600 text-white text-xs font-semibold"
                      >
                        {t('Effacer', 'Wipe')}
                      </button>
                    </div>
                  </div>
                </div>
              </div>

              {/* Journal des opérations */}
              <div className={`p-5 rounded-2xl border ${isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200'} space-y-2`}>
                <h2 className="font-semibold text-sm">{t('Journal d’audit récent', 'Recent Audit Log')}</h2>
                <div className="space-y-1.5 max-h-48 overflow-y-auto text-xs">
                  {state.auditLog.map((a) => (
                    <div key={a.id} className="flex justify-between gap-2 text-slate-500 dark:text-slate-400">
                      <span><strong className="text-slate-700 dark:text-slate-200">[{a.time}]</strong> {a.action}</span>
                    </div>
                  ))}
                </div>
              </div>
            </section>
          )}

          {/* MODULE 14 : AIDE ET ASSISTANCE */}
          {activeNav === 'help' && (
            <section className="space-y-6">
              <div>
                <h1 className="text-xl sm:text-2xl font-bold">{t('Aide, documentation et installation Windows', 'Help, Guides & Windows Installer')}</h1>
                <p className="text-sm text-slate-500 dark:text-slate-400">
                  {t(
                    'Livrables prévus : SMART_SMS_MANAGER_SETUP.exe, SMART_SMS_MANAGER.exe, application Android compagnon et guides.',
                    'Planned deliverables: SMART_SMS_MANAGER_SETUP.exe, SMART_SMS_MANAGER.exe, Android companion app & guides.'
                  )}
                </p>
              </div>

              <div className="grid grid-cols-1 md:grid-cols-2 gap-5">
                <div className={`p-5 rounded-2xl border ${isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200'} space-y-2 text-xs sm:text-sm`}>
                  <h2 className="font-bold text-base">Installation Windows (x64 / ARM64)</h2>
                  <p className="text-slate-500 dark:text-slate-400">
                    Compatible Windows 10 et Windows 11. Conserve la base locale et les paramètres lors des mises à jour.
                  </p>
                  <ul className="list-disc pl-5 space-y-1 text-slate-600 dark:text-slate-300">
                    <li>Installeur : <code className="font-mono">SMART_SMS_MANAGER_SETUP.exe</code></li>
                    <li>Exécutable principal : <code className="font-mono">SMART_SMS_MANAGER.exe</code></li>
                    <li>Raccourci bureau, menu Démarrer et désinstalleur propre inclus.</li>
                  </ul>
                </div>

                <div className={`p-5 rounded-2xl border ${isDark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200'} space-y-2 text-xs sm:text-sm`}>
                  <h2 className="font-bold text-base">Dépannage & Bonnes pratiques</h2>
                  <ul className="list-disc pl-5 space-y-1 text-slate-600 dark:text-slate-300">
                    <li><strong>SIM indisponible :</strong> l’envoi est suspendu plutôt que basculé silencieusement sur une autre SIM.</li>
                    <li><strong>Statut « Transmis au réseau » :</strong> aucun renvoi automatique n’est effectué sans confirmation d’échec.</li>
                    <li><strong>Respect anti-spam :</strong> respectez toujours le consentement et la liste d’opposition (STOP).</li>
                  </ul>
                </div>
              </div>
            </section>
          )}
        </main>
      </div>
    </div>
  );
}

function KpiCard({ dark, label, value, accent }) {
  const accentColors = {
    emerald: 'text-emerald-600 dark:text-emerald-400',
    sky: 'text-sky-600 dark:text-sky-400',
    teal: 'text-teal-600 dark:text-teal-400',
    amber: 'text-amber-500',
    indigo: 'text-indigo-500',
    slate: 'text-slate-500 dark:text-slate-300',
    rose: 'text-rose-500',
  };

  return (
    <div className={`p-4 rounded-2xl border ${dark ? 'bg-slate-900 border-slate-800' : 'bg-white border-slate-200'}`}>
      <div className="text-xs text-slate-500 dark:text-slate-400 truncate">{label}</div>
      <div className={`text-lg sm:text-xl font-bold mt-1 truncate ${accentColors[accent] || ''}`}>{value}</div>
    </div>
  );
}

function StatusBadge({ status }) {
  const isGood = ['Valide', 'Confirmé livré', 'Terminé', 'Connecté'].includes(status);
  const isMid = ['À vérifier', 'Transmis au réseau', 'Accepté par le téléphone', 'En attente', 'En cours'].includes(status);

  const cls = isGood
    ? 'bg-emerald-500/15 text-emerald-600 dark:text-emerald-400 border-emerald-500/30'
    : isMid
    ? 'bg-amber-500/15 text-amber-600 dark:text-amber-400 border-amber-500/30'
    : 'bg-rose-500/15 text-rose-600 dark:text-rose-400 border-rose-500/30';

  return <span className={`inline-block px-2 py-0.5 rounded-full text-[11px] font-semibold border ${cls}`}>{status}</span>;
}
