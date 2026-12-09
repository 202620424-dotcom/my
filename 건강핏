import React, { useState, useEffect, useMemo, useRef } from 'react';
import {
  Heart,
  Activity,
  ShieldCheck,
  User,
  Users,
  Plus,
  X,
  Copy,
  RefreshCw,
  CheckCircle2,
  AlertTriangle,
  Bell,
  Calendar,
  Pill,
  Wind,
  Droplet,
  Brain,
  FileText,
  ArrowRight,
  Check,
  Sparkles,
  TrendingUp,
  Info,
  LogOut,
  Volume2,
  Clock,
  MapPin,
  Phone,
  PhoneCall,
  Siren,
  Navigation,
  Trash2,
  Edit3,
  Footprints,
  Flame,
  Award
} from 'lucide-react';
import {
  LineChart,
  Line,
  BarChart,
  Bar,
  XAxis,
  YAxis,
  CartesianGrid,
  Tooltip,
  ResponsiveContainer,
  ReferenceLine
} from 'recharts';

// 기본 제공 질병 목록 및 메타데이터
const PRESET_CONDITIONS = [
  { id: 'hypertension', name: '고혈압', icon: Heart, color: 'rose', desc: '혈압 및 맥박 집중 관리' },
  { id: 'diabetes', name: '당뇨', icon: Droplet, color: 'blue', desc: '공복 및 식후 혈당 체크' },
  { id: 'pediatric_diabetes', name: '소아당뇨', icon: Droplet, color: 'sky', desc: '성장기 혈당 및 인슐린 관리' },
  { id: 'dementia', name: '치매', icon: Brain, color: 'purple', desc: '인지 퀴즈, 복약 및 안전 확인' },
  { id: 'liver', name: '간 질환', icon: ShieldCheck, color: 'amber', desc: 'AST/ALT 수치 및 피로도 체크' },
  { id: 'asthma', name: '천식', icon: Wind, color: 'teal', desc: '호흡 상태(PEF) 및 흡입기 기록' },
];

// 초기 샘플 데이터 (최근 7일 추이 시각화용)
const INITIAL_HISTORY = [
  { date: '11/20', sys: 128, dia: 82, pulse: 72, glucose: 108, ast: 34, alt: 31, pef: 430, cognitiveScore: 100, medTaken: true, fatigue: '보통', steps: 8420 },
  { date: '11/21', sys: 132, dia: 85, pulse: 75, glucose: 115, ast: 36, alt: 33, pef: 420, cognitiveScore: 100, medTaken: true, fatigue: '보통', steps: 9650 },
  { date: '11/22', sys: 125, dia: 80, pulse: 70, glucose: 102, ast: 33, alt: 30, pef: 440, cognitiveScore: 100, medTaken: true, fatigue: '좋음', steps: 12180 },
  { date: '11/23', sys: 138, dia: 88, pulse: 78, glucose: 124, ast: 38, alt: 35, pef: 410, cognitiveScore: 80, medTaken: true, fatigue: '피곤함', steps: 5340 },
  { date: '11/24', sys: 130, dia: 84, pulse: 73, glucose: 112, ast: 35, alt: 32, pef: 425, cognitiveScore: 100, medTaken: true, fatigue: '좋음', steps: 10450 },
  { date: '11/25', sys: 134, dia: 86, pulse: 74, glucose: 118, ast: 37, alt: 34, pef: 415, cognitiveScore: 100, medTaken: true, fatigue: '보통', steps: 9890 },
  { date: '오늘', sys: 129, dia: 83, pulse: 71, glucose: 110, ast: 35, alt: 32, pef: 435, cognitiveScore: 100, medTaken: true, fatigue: '좋음', steps: 11240 },
];

// 랜덤 6자리 영숫자 연결 코드 생성기 (예: HF-8492 또는 6자리 코드)
const generateConnectionCode = () => {
  const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';
  let result = '';
  for (let i = 0; i < 6; i++) {
    result += chars.charAt(Math.floor(Math.random() * chars.length));
  }
  return result;
};

// Web Audio API를 이용한 부드러운 알림 차임벨 소리 재생 함수
const playAlarmChime = () => {
  try {
    const AudioCtx = window.AudioContext || window.webkitAudioContext;
    if (!AudioCtx) return;
    const ctx = new AudioCtx();
    const notes = [523.25, 659.25, 783.99, 1046.5]; // 도-미-솔-도 화음
    notes.forEach((freq, idx) => {
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();
      osc.type = 'sine';
      osc.frequency.setValueAtTime(freq, ctx.currentTime + idx * 0.16);
      gain.gain.setValueAtTime(0.22, ctx.currentTime + idx * 0.16);
      gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + idx * 0.16 + 0.55);
      osc.connect(gain);
      gain.connect(ctx.destination);
      osc.start(ctx.currentTime + idx * 0.16);
      osc.stop(ctx.currentTime + idx * 0.16 + 0.6);
    });
  } catch (err) {
    // 오디오 자동재생 제한 시 무시
  }
};

// 한국어 AI 음성(TTS)으로 사용자 지정 문구 읽기 함수
const speakKoreanVoice = (message) => {
  try {
    if (!('speechSynthesis' in window)) return;
    window.speechSynthesis.cancel();
    const utterance = new SpeechSynthesisUtterance(message);
    utterance.lang = 'ko-KR';
    utterance.rate = 0.95;
    utterance.pitch = 1.05;
    window.speechSynthesis.speak(utterance);
  } catch (err) {
    // TTS 미지원 환경 방어
  }
};

export default function App() {
  // 온보딩 완료 여부 및 현재 활성 모드 ('onboarding' | 'patient' | 'guardian')
  const [hasOnboarded, setHasOnboarded] = useState(false);
  const [activeMode, setActiveMode] = useState('patient'); // 'patient' 또는 'guardian'

  // 환자 프로필 상태
  const [patientProfile, setPatientProfile] = useState({
    name: '김건강',
    age: '68',
    conditions: ['고혈압', '간 질환', '치매'], // 기본 선택된 질환
    connectionCode: 'HF8492',
    isProfileModalOpen: false,
  });

  // '기타' 질병 직접 입력 상태
  const [showCustomInput, setShowCustomInput] = useState(false);
  const [customConditionText, setCustomConditionText] = useState('');

  // 보호자 연동 상태
  const [guardianInputCode, setGuardianInputCode] = useState('');
  const [linkedPatientCode, setLinkedPatientCode] = useState(null);
  const [guardianAlertMsg, setGuardianAlertMsg] = useState('');

  // 건강 수치 기록 및 히스토리 상태
  const [healthHistory, setHealthHistory] = useState(INITIAL_HISTORY);
  const [activeChartMetric, setActiveChartMetric] = useState('bp'); // 'bp' | 'glucose' | 'liver' | 'asthma' | 'steps'

  // 활동량(걸음 수) 상태 및 일일 목표
  const [dailyStepGoal, setDailyStepGoal] = useState(10000);
  const [customStepInput, setCustomStepInput] = useState('');
  const [isEditingStepGoal, setIsEditingStepGoal] = useState(false);

  // 오늘의 건강 입력 폼 상태
  const [bpForm, setBpForm] = useState({ sys: '129', dia: '83', pulse: '71' });
  const [glucoseForm, setGlucoseForm] = useState({ value: '110', type: '공복' });
  const [liverForm, setLiverForm] = useState({ ast: '35', alt: '32', fatigue: '좋음', jaundice: false });
  const [asthmaForm, setAsthmaForm] = useState({ pef: '435', comfort: '편안함', inhalerUsed: false });
  
  // 치매 인지/생활 체크 상태
  const todayObj = new Date();
  const daysOfWeek = ['일요일', '월요일', '화요일', '수요일', '목요일', '금요일', '토요일'];
  const actualDayName = daysOfWeek[todayObj.getDay()];
  const [dementiaCheck, setDementiaCheck] = useState({
    selectedDay: actualDayName,
    medMorning: true,
    medEvening: false,
    safetyStatus: '집 안에서 안전하게 휴식 중',
    quizSolved: true,
  });

  // 커스텀 토스트 메시지 상태
  const [toast, setToast] = useState(null);

  // ---------------------------------------------------------------------------
  // 신규 기능 1: AI 음성 복약 알람 상태
  // ---------------------------------------------------------------------------
  const [medAlarms, setMedAlarms] = useState([
    {
      id: 1,
      medName: '아침 혈압약 & 간장약',
      time: '08:30',
      voiceMessage: '약 먹을 시간입니다 어머님, 물 한 컵과 함께 아침 약을 드세요.',
      enabled: true,
      takenToday: true,
    },
    {
      id: 2,
      medName: '점심 영양제 및 소아당뇨 체크',
      time: '13:00',
      voiceMessage: '약 먹을 시간이에요 공주님! 식사 후 약 챙겨 먹을 시간입니다.',
      enabled: true,
      takenToday: false,
    },
    {
      id: 3,
      medName: '저녁 치매 예방 및 혈압약',
      time: '19:30',
      voiceMessage: '약 먹을 시간입니다 아버님, 오늘도 건강하게 저녁 약 복용하세요.',
      enabled: true,
      takenToday: false,
    },
  ]);

  const [newAlarmForm, setNewAlarmForm] = useState({
    medName: '',
    time: '09:00',
    voiceMessage: '약 먹을 시간입니다 어머님',
  });

  // 현재 울리고 있는 AI 음성 알람 모달 상태
  const [ringingAlarm, setRingingAlarm] = useState(null);
  const triggeredMinuteRef = useRef('');

  // ---------------------------------------------------------------------------
  // 신규 기능 2: 실시간 환자 위치 상태
  // ---------------------------------------------------------------------------
  const [patientLocation, setPatientLocation] = useState({
    lat: 37.4563,
    lng: 126.7052,
    address: '인천광역시 남동구 구월동 (자택 안심 구역)',
    statusText: '자택 안심 구역 내 머무르는 중',
    isSafeZone: true,
    updatedAt: '방금 전',
    source: 'GPS 실시간 동기화',
    isLoading: false,
  });

  // ---------------------------------------------------------------------------
  // 신규 기능 3: 긴급 119/112 및 가족 원터치 연락처 상태
  // ---------------------------------------------------------------------------
  const [familyContacts, setFamilyContacts] = useState([
    { id: 1, relation: '엄마', name: '이사랑', phone: '010-1234-5678' },
    { id: 2, relation: '아빠', name: '김든든', phone: '010-2345-6789' },
    { id: 3, relation: '오빠', name: '김민준', phone: '010-3456-7890' },
    { id: 4, relation: '할머니', name: '박순자', phone: '010-4567-8901' },
    { id: 5, relation: '할아버지', name: '김철수', phone: '010-5678-9012' },
  ]);

  const [showAddContactForm, setShowAddContactForm] = useState(false);
  const [newContactForm, setNewContactForm] = useState({
    relation: '엄마',
    customRelation: '',
    name: '',
    phone: '',
  });

  // 긴급 신고(119/112) 및 가족 전화 발신 모달 상태
  const [emergencyModal, setEmergencyModal] = useState(null); // { service: '119' | '112', title: string }
  const [activeCallOverlay, setActiveCallOverlay] = useState(null); // { relation, name, phone }

  const showToast = (message, type = 'success') => {
    setToast({ message, type });
    setTimeout(() => {
      setToast(null);
    }, 3200);
  };

  // 질병 선택/해제 토글
  const toggleCondition = (conditionName) => {
    setPatientProfile((prev) => {
      const exists = prev.conditions.includes(conditionName);
      if (exists) {
        return { ...prev, conditions: prev.conditions.filter((c) => c !== conditionName) };
      } else {
        return { ...prev, conditions: [...prev.conditions, conditionName] };
      }
    });
  };

  // '기타' 질병 추가 핸들러
  const handleAddCustomCondition = (e) => {
    e.preventDefault();
    const trimmed = customConditionText.trim();
    if (!trimmed) return;
    if (patientProfile.conditions.includes(trimmed)) {
      showToast('이미 등록된 질병입니다.', 'warning');
      return;
    }
    setPatientProfile((prev) => ({
      ...prev,
      conditions: [...prev.conditions, trimmed],
    }));
    setCustomConditionText('');
    setShowCustomInput(false);
    showToast(`'${trimmed}' 항목이 추가되었습니다.`);
  };

  // 연결 코드 복사
  const handleCopyCode = () => {
    navigator.clipboard?.writeText(patientProfile.connectionCode);
    showToast(`연결 코드 [${patientProfile.connectionCode}]가 복사되었습니다.`);
  };

  // 새 연결 코드 발급
  const handleRegenerateCode = () => {
    const newCode = generateConnectionCode();
    setPatientProfile((prev) => ({ ...prev, connectionCode: newCode }));
    if (linkedPatientCode) {
      setLinkedPatientCode(null);
    }
    showToast(`새로운 연결 코드 [${newCode}]가 발급되었습니다.`);
  };

  // 보호자 연동 시도
  const handleConnectGuardian = (codeToTry) => {
    const cleanCode = (codeToTry || guardianInputCode).trim().toUpperCase();
    if (!cleanCode) {
      setGuardianAlertMsg('연결 코드를 입력해주세요.');
      return;
    }
    if (cleanCode === patientProfile.connectionCode) {
      setLinkedPatientCode(cleanCode);
      setGuardianInputCode(cleanCode);
      setGuardianAlertMsg('');
      showToast(`${patientProfile.name}님과 성공적으로 연동되었습니다!`);
    } else {
      setGuardianAlertMsg('일치하는 환자 연결 코드를 찾을 수 없습니다. 코드를 다시 확인해주세요.');
    }
  };

  // 건강 수치 저장 및 '오늘' 데이터 업데이트
  const updateTodayHistory = (updates) => {
    setHealthHistory((prev) => {
      const copy = [...prev];
      const lastIdx = copy.length - 1;
      copy[lastIdx] = { ...copy[lastIdx], ...updates };
      return copy;
    });
    showToast('오늘의 건강 기록이 저장되어 보호자에게 공유됩니다.');
  };

  // 걸음 수 추가 및 직접 설정 핸들러
  const handleAddSteps = (deltaSteps) => {
    const currentSteps = healthHistory[healthHistory.length - 1]?.steps || 0;
    const nextSteps = Math.max(0, currentSteps + deltaSteps);
    updateTodayHistory({ steps: nextSteps });
  };

  const handleSetCustomSteps = (e) => {
    e.preventDefault();
    const parsed = Number(customStepInput);
    if (Number.isNaN(parsed) || parsed < 0) {
      showToast('올바른 걸음 수를 입력해주세요.', 'warning');
      return;
    }
    updateTodayHistory({ steps: Math.round(parsed) });
    setCustomStepInput('');
  };

  // 걸음 수 만보 단위 및 활동 상태 계산 헬퍼
  const formatManBo = (steps) => {
    const man = steps / 10000;
    return `${man.toFixed(2)}만 보`;
  };

  const evaluateActivity = (steps, goal) => {
    if (steps < 1000) {
      return {
        label: '활동 부족 (움직임 적음)',
        level: 'low',
        color: 'text-amber-700 bg-amber-50 border-amber-200',
      };
    }
    if (steps >= goal) {
      return {
        label: '목표 달성 (활발함)',
        level: 'goal',
        color: 'text-emerald-700 bg-emerald-50 border-emerald-200',
      };
    }
    return {
      label: '양호 (꾸준히 걷는 중)',
      level: 'normal',
      color: 'text-sky-700 bg-sky-50 border-sky-200',
    };
  };

  // AI 알람 울리기 실행 (차임벨 + AI 목소리 + 화면 팝업)
  const triggerAlarmNow = (alarm) => {
    setRingingAlarm(alarm);
    playAlarmChime();
    setTimeout(() => {
      speakKoreanVoice(alarm.voiceMessage);
    }, 650);
  };

  // 매 10초마다 현재 시각(HH:MM)과 설정된 알람 시각 비교
  useEffect(() => {
    const interval = setInterval(() => {
      const now = new Date();
      const hh = String(now.getHours()).padStart(2, '0');
      const mm = String(now.getMinutes()).padStart(2, '0');
      const currentHHMM = `${hh}:${mm}`;

      if (triggeredMinuteRef.current === currentHHMM) return;

      const matched = medAlarms.find((a) => a.enabled && a.time === currentHHMM);
      if (matched) {
        triggeredMinuteRef.current = currentHHMM;
        triggerAlarmNow(matched);
      }
    }, 10000);

    return () => clearInterval(interval);
  }, [medAlarms]);

  // 새 복약 알람 추가 핸들러
  const handleAddMedAlarm = (e) => {
    e.preventDefault();
    if (!newAlarmForm.medName.trim() || !newAlarmForm.voiceMessage.trim()) {
      showToast('약 이름과 AI 음성 안내 문구를 입력해주세요.', 'warning');
      return;
    }
    const created = {
      id: Date.now(),
      medName: newAlarmForm.medName.trim(),
      time: newAlarmForm.time,
      voiceMessage: newAlarmForm.voiceMessage.trim(),
      enabled: true,
      takenToday: false,
    };
    setMedAlarms((prev) => [...prev, created]);
    setNewAlarmForm({
      medName: '',
      time: '09:00',
      voiceMessage: '약 먹을 시간입니다 어머님',
    });
    showToast(`'${created.medName}' AI 음성 알람이 등록되었습니다.`);
  };

  // 복약 완료 토글 핸들러
  const toggleAlarmTaken = (id) => {
    setMedAlarms((prev) =>
      prev.map((item) => (item.id === id ? { ...item, takenToday: !item.takenToday } : item))
    );
    showToast('복약 상태가 업데이트되어 보호자 화면에 반영되었습니다.');
  };

  // 실시간 GPS 위치 새로고침 핸들러
  const handleRefreshLocation = () => {
    setPatientLocation((prev) => ({ ...prev, isLoading: true }));
    const nowStr = new Date().toLocaleTimeString('ko-KR', { hour: '2-digit', minute: '2-digit', second: '2-digit' });

    if ('geolocation' in navigator) {
      navigator.geolocation.getCurrentPosition(
        (pos) => {
          const { latitude, longitude } = pos.coords;
          setPatientLocation({
            lat: Number(latitude.toFixed(5)),
            lng: Number(longitude.toFixed(5)),
            address: `현재 GPS 위치 (${latitude.toFixed(4)}, ${longitude.toFixed(4)})`,
            statusText: '실시간 GPS 위치 공유 중 (안심 구역)',
            isSafeZone: true,
            updatedAt: nowStr,
            source: '실시간 기기 GPS',
            isLoading: false,
          });
          showToast('환자의 실시간 현재 위치가 갱신되어 보호자에게 공유되었습니다.');
        },
        () => {
          // 권한 거부 시 시뮬레이션 좌표 미세 이동으로 실시간 갱신 표현
          const jitterLat = Number((37.4563 + (Math.random() - 0.5) * 0.0012).toFixed(5));
          const jitterLng = Number((126.7052 + (Math.random() - 0.5) * 0.0012).toFixed(5));
          setPatientLocation({
            lat: jitterLat,
            lng: jitterLng,
            address: '인천광역시 남동구 구월동 인근 (위치 공유 활성)',
            statusText: '자택 안심 구역 내 머무르는 중',
            isSafeZone: true,
            updatedAt: nowStr,
            source: '안심 위치 네트워크',
            isLoading: false,
          });
          showToast('현재 위치가 최신 상태로 업데이트되었습니다.');
        },
        { timeout: 5000 }
      );
    } else {
      setPatientLocation((prev) => ({
        ...prev,
        updatedAt: nowStr,
        isLoading: false,
      }));
      showToast('현재 위치가 업데이트되었습니다.');
    }
  };

  // 가족 연락처 추가 핸들러
  const handleAddFamilyContact = (e) => {
    e.preventDefault();
    const finalRelation =
      newContactForm.relation === '기타 직접 입력'
        ? newContactForm.customRelation.trim() || '가족'
        : newContactForm.relation;

    if (!newContactForm.name.trim() || !newContactForm.phone.trim()) {
      showToast('이름과 전화번호를 모두 입력해주세요.', 'warning');
      return;
    }

    const added = {
      id: Date.now(),
      relation: finalRelation,
      name: newContactForm.name.trim(),
      phone: newContactForm.phone.trim(),
    };
    setFamilyContacts((prev) => [...prev, added]);
    setNewContactForm({ relation: '엄마', customRelation: '', name: '', phone: '' });
    setShowAddContactForm(false);
    showToast(`${added.relation}(${added.name}) 연락처가 추가되었습니다.`);
  };

  // 상태 판정 유틸리티 함수들
  const evaluateBP = (sys, dia) => {
    const s = Number(sys);
    const d = Number(dia);
    if (s >= 140 || d >= 90) return { label: '위험 (고혈압)', level: 'danger', color: 'text-rose-600 bg-rose-50 border-rose-200' };
    if (s >= 130 || d >= 85) return { label: '주의 (경계)', level: 'warning', color: 'text-amber-600 bg-amber-50 border-amber-200' };
    return { label: '정상', level: 'normal', color: 'text-emerald-600 bg-emerald-50 border-emerald-200' };
  };

  const evaluateGlucose = (val, type) => {
    const v = Number(val);
    if (type === '공복') {
      if (v >= 126) return { label: '위험 (고혈당)', level: 'danger', color: 'text-rose-600 bg-rose-50 border-rose-200' };
      if (v >= 100) return { label: '주의 (공복장애)', level: 'warning', color: 'text-amber-600 bg-amber-50 border-amber-200' };
      if (v < 70) return { label: '위험 (저혈당)', level: 'danger', color: 'text-rose-600 bg-rose-50 border-rose-200' };
      return { label: '정상', level: 'normal', color: 'text-emerald-600 bg-emerald-50 border-emerald-200' };
    } else {
      if (v >= 200) return { label: '위험 (고혈당)', level: 'danger', color: 'text-rose-600 bg-rose-50 border-rose-200' };
      if (v >= 140) return { label: '주의', level: 'warning', color: 'text-amber-600 bg-amber-50 border-amber-200' };
      return { label: '정상', level: 'normal', color: 'text-emerald-600 bg-emerald-50 border-emerald-200' };
    }
  };

  const evaluateLiver = (ast, alt, jaundice) => {
    const a1 = Number(ast);
    const a2 = Number(alt);
    if (a1 > 80 || a2 > 80 || jaundice) return { label: '위험 (전문의 상담)', level: 'danger', color: 'text-rose-600 bg-rose-50 border-rose-200' };
    if (a1 > 40 || a2 > 40) return { label: '주의 (수치 상승)', level: 'warning', color: 'text-amber-600 bg-amber-50 border-amber-200' };
    return { label: '정상 범위', level: 'normal', color: 'text-emerald-600 bg-emerald-50 border-emerald-200' };
  };

  const evaluateAsthma = (pef, comfort) => {
    const p = Number(pef);
    if (p < 300 || comfort === '답답함/쌕쌕거림') return { label: '위험 (호흡 주의)', level: 'danger', color: 'text-rose-600 bg-rose-50 border-rose-200' };
    if (p < 380 || comfort === '약간 답답함') return { label: '주의', level: 'warning', color: 'text-amber-600 bg-amber-50 border-amber-200' };
    return { label: '안정적', level: 'normal', color: 'text-emerald-600 bg-emerald-50 border-emerald-200' };
  };

  // 현재 위험 수치 알림 목록 계산 (보호자 대시보드 및 상단 배지용)
  const activeAlerts = useMemo(() => {
    const alerts = [];
    const todayData = healthHistory[healthHistory.length - 1];

    if (patientProfile.conditions.includes('고혈압') || patientProfile.conditions.includes('간 질환')) {
      const bpStatus = evaluateBP(todayData.sys, todayData.dia);
      if (bpStatus.level === 'danger') {
        alerts.push({
          title: '혈압 위험 수치 감지',
          desc: `현재 혈압 ${todayData.sys}/${todayData.dia} mmHg로 높은 상태입니다.`,
        });
      }
    }

    if (patientProfile.conditions.includes('당뇨') || patientProfile.conditions.includes('소아당뇨')) {
      const gStatus = evaluateGlucose(todayData.glucose, glucoseForm.type);
      if (gStatus.level === 'danger') {
        alerts.push({
          title: '혈당 이상 수치 감지',
          desc: `측정 혈당이 ${todayData.glucose} mg/dL (${glucoseForm.type})입니다. 즉시 확인이 필요합니다.`,
        });
      }
    }

    if (patientProfile.conditions.includes('간 질환')) {
      const lStatus = evaluateLiver(todayData.ast, todayData.alt, liverForm.jaundice);
      if (lStatus.level === 'danger') {
        alerts.push({
          title: '간 기능 수치 주의/위험',
          desc: `AST ${todayData.ast} / ALT ${todayData.alt} IU/L 또는 이상 증상이 기록되었습니다.`,
        });
      }
    }

    if (patientProfile.conditions.includes('천식')) {
      const aStatus = evaluateAsthma(todayData.pef, asthmaForm.comfort);
      if (aStatus.level === 'danger') {
        alerts.push({
          title: '호흡 상태 위험 알림',
          desc: `최대호기유속(PEF) ${todayData.pef} L/min, 호흡 상태가 좋지 않습니다.`,
        });
      }
    }

    if (patientProfile.conditions.includes('치매')) {
      if (!dementiaCheck.quizSolved) {
        alerts.push({
          title: '오늘의 요일 인지 퀴즈 오답',
          desc: `환자분이 오늘 요일을 '${dementiaCheck.selectedDay}'(으)로 선택했습니다.`,
        });
      }
      if (!dementiaCheck.medMorning) {
        alerts.push({
          title: '아침 복약 미완료',
          desc: '아침 약 복용 체크가 아직 완료되지 않았습니다.',
        });
      }
    }

    if ((todayData.steps ?? 0) < 1000) {
      alerts.push({
        title: '오늘 활동량(걸음 수) 매우 적음',
        desc: `현재 걸음 수가 ${(todayData.steps ?? 0).toLocaleString()}보입니다. 안부 확인이나 가벼운 실내 스트레칭을 권장합니다.`,
      });
    }

    return alerts;
  }, [healthHistory, patientProfile.conditions, glucoseForm.type, liverForm.jaundice, asthmaForm.comfort, dementiaCheck]);

  // 질병 보유 여부 확인 헬퍼
  const hasCondition = (name) => patientProfile.conditions.includes(name);
  const showBPModule = hasCondition('고혈압') || hasCondition('간 질환') || patientProfile.conditions.length === 0;
  const showGlucoseModule = hasCondition('당뇨') || hasCondition('소아당뇨');
  const showLiverModule = hasCondition('간 질환');
  const showDementiaModule = hasCondition('치매');
  const showAsthmaModule = hasCondition('천식');
  const otherCustomConditions = patientProfile.conditions.filter(
    (c) => !PRESET_CONDITIONS.some((p) => p.name === c)
  );

  // ---------------------------------------------------------------------------
  // 1. 온보딩 화면 (첫 접속 시 역할 및 기본 정보 설정)
  // ---------------------------------------------------------------------------
  if (!hasOnboarded) {
    return (
      <div className="min-h-screen bg-gradient-to-br from-emerald-50 via-teal-50 to-cyan-50 flex items-center justify-center p-4 sm:p-6 font-sans text-slate-800">
        <div className="max-w-2xl w-full bg-white rounded-3xl shadow-xl border border-emerald-100 overflow-hidden">
          {/* 상단 브랜드 헤더 */}
          <div className="bg-gradient-to-r from-emerald-600 to-teal-600 p-8 text-white text-center">
            <div className="inline-flex items-center justify-center w-16 h-16 rounded-2xl bg-white/20 backdrop-blur-sm mb-4">
              <Heart className="w-9 h-9 text-white fill-white" />
            </div>
            <h1 className="text-3xl sm:text-4xl font-extrabold tracking-tight mb-2">
              건강핏 <span className="font-light text-emerald-100">HealthFit</span>
            </h1>
            <p className="text-emerald-50 text-base sm:text-lg max-w-md mx-auto">
              환자의 소중한 건강 수치를 한눈에 기록하고, 보호자와 실시간으로 안전하게 연결합니다.
            </p>
          </div>

          <div className="p-6 sm:p-8 space-y-8">
            {/* 역할 선택 */}
            <div>
              <h2 className="text-lg font-bold text-slate-800 mb-3 flex items-center gap-2">
                <span className="w-7 h-7 rounded-full bg-emerald-100 text-emerald-700 inline-flex items-center justify-center text-sm font-extrabold">1</span>
                어떤 분이 사용하시나요?
              </h2>
              <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <button
                  type="button"
                  onClick={() => setActiveMode('patient')}
                  className={`p-5 rounded-2xl border-2 text-left transition-all flex items-start gap-4 ${
                    activeMode === 'patient'
                      ? 'border-emerald-600 bg-emerald-50/70 shadow-md ring-2 ring-emerald-200'
                      : 'border-slate-200 hover:border-emerald-300 bg-white'
                  }`}
                >
                  <div className={`p-3 rounded-xl ${activeMode === 'patient' ? 'bg-emerald-600 text-white' : 'bg-slate-100 text-slate-600'}`}>
                    <User className="w-7 h-7" />
                  </div>
                  <div>
                    <div className="font-extrabold text-lg text-slate-900">환자 (본인)</div>
                    <p className="text-sm text-slate-600 mt-1">
                      내 질병을 선택하고 매일 혈압, 혈당, 컨디션을 기록합니다.
                    </p>
                  </div>
                </button>

                <button
                  type="button"
                  onClick={() => setActiveMode('guardian')}
                  className={`p-5 rounded-2xl border-2 text-left transition-all flex items-start gap-4 ${
                    activeMode === 'guardian'
                      ? 'border-teal-600 bg-teal-50/70 shadow-md ring-2 ring-teal-200'
                      : 'border-slate-200 hover:border-teal-300 bg-white'
                  }`}
                >
                  <div className={`p-3 rounded-xl ${activeMode === 'guardian' ? 'bg-teal-600 text-white' : 'bg-slate-100 text-slate-600'}`}>
                    <Users className="w-7 h-7" />
                  </div>
                  <div>
                    <div className="font-extrabold text-lg text-slate-900">보호자 (가족)</div>
                    <p className="text-sm text-slate-600 mt-1">
                      연결 코드를 입력해 가족의 건강 수치와 위험 알림을 확인합니다.
                    </p>
                  </div>
                </button>
              </div>
            </div>

            {/* 환자 기본 프로필 설정 */}
            <div className="bg-slate-50 p-5 rounded-2xl border border-slate-200/80 space-y-4">
              <h2 className="text-lg font-bold text-slate-800 flex items-center gap-2">
                <span className="w-7 h-7 rounded-full bg-emerald-100 text-emerald-700 inline-flex items-center justify-center text-sm font-extrabold">2</span>
                {activeMode === 'patient' ? '내 기본 정보 및 관리 질환 설정' : '연동 테스트용 기본 환자 프로필'}
              </h2>
              <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label className="block text-sm font-bold text-slate-700 mb-1">환자 성함</label>
                  <input
                    type="text"
                    value={patientProfile.name}
                    onChange={(e) => setPatientProfile({ ...patientProfile, name: e.target.value })}
                    placeholder="예: 김건강"
                    className="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-none focus:ring-2 focus:ring-emerald-500 text-base font-medium bg-white"
                  />
                </div>
                <div>
                  <label className="block text-sm font-bold text-slate-700 mb-1">연세 (나이)</label>
                  <input
                    type="number"
                    value={patientProfile.age}
                    onChange={(e) => setPatientProfile({ ...patientProfile, age: e.target.value })}
                    placeholder="예: 68"
                    className="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-none focus:ring-2 focus:ring-emerald-500 text-base font-medium bg-white"
                  />
                </div>
              </div>
              <p className="text-xs text-slate-500 flex items-center gap-1.5">
                <Info className="w-4 h-4 text-emerald-600 shrink-0" />
                시작 후 상단 메뉴에서 언제든 [환자 모드]와 [보호자 모드]를 오가며 연동을 테스트할 수 있습니다.
              </p>
            </div>

            <button
              type="button"
              onClick={() => setHasOnboarded(true)}
              className="w-full py-4 px-6 bg-gradient-to-r from-emerald-600 to-teal-600 hover:from-emerald-700 hover:to-teal-700 text-white font-extrabold text-lg rounded-2xl shadow-lg shadow-emerald-200 transition-all flex items-center justify-center gap-2"
            >
              건강핏 시작하기
              <ArrowRight className="w-5 h-5" />
            </button>
          </div>
        </div>
      </div>
    );
  }

  // ---------------------------------------------------------------------------
  // 2. 메인 대시보드 화면 (상단 모드 전환 헤더 + 환자/보호자 뷰)
  // ---------------------------------------------------------------------------
  const todayMetrics = healthHistory[healthHistory.length - 1];

  return (
    <div className="min-h-screen bg-slate-50 text-slate-800 font-sans pb-16">
      {/* 토스트 알림 배너 */}
      {toast && (
        <div className="fixed bottom-6 left-1/2 -translate-x-1/2 z-50 animate-bounce">
          <div
            className={`px-6 py-3.5 rounded-2xl shadow-xl font-bold text-white flex items-center gap-2.5 text-base ${
              toast.type === 'warning' ? 'bg-amber-600' : 'bg-emerald-700'
            }`}
          >
            <CheckCircle2 className="w-5 h-5 shrink-0" />
            <span>{toast.message}</span>
          </div>
        </div>
      )}

      {/* ===================================================================== */}
      {/* 모달 1: AI 음성 복약 알람 팝업 (울릴 때 표시)                         */}
      {/* ===================================================================== */}
      {ringingAlarm && (
        <div className="fixed inset-0 z-50 bg-slate-900/75 backdrop-blur-sm flex items-center justify-center p-4">
          <div className="bg-white rounded-3xl max-w-md w-full p-7 shadow-2xl border-4 border-emerald-500 text-center space-y-5 animate-in fade-in zoom-in-95">
            <div className="w-20 h-20 rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center mx-auto animate-bounce">
              <Volume2 className="w-11 h-11" />
            </div>
            <div>
              <span className="inline-block px-3 py-1 rounded-full bg-emerald-100 text-emerald-800 text-xs font-extrabold mb-2">
                ⏰ {ringingAlarm.time} AI 음성 복약 알림
              </span>
              <h3 className="text-2xl font-black text-slate-900">{ringingAlarm.medName}</h3>
              <div className="mt-3 p-4 rounded-2xl bg-amber-50 border border-amber-200 text-amber-950 font-extrabold text-lg leading-snug">
                “{ringingAlarm.voiceMessage}”
              </div>
            </div>

            <div className="flex flex-col gap-2.5 pt-2">
              <button
                type="button"
                onClick={() => {
                  setMedAlarms((prev) =>
                    prev.map((a) => (a.id === ringingAlarm.id ? { ...a, takenToday: true } : a))
                  );
                  window.speechSynthesis?.cancel();
                  setRingingAlarm(null);
                  showToast('복용 완료로 기록되었습니다! 보호자에게도 알림이 전달됩니다.');
                }}
                className="w-full py-4 rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold text-lg shadow-md flex items-center justify-center gap-2"
              >
                <CheckCircle2 className="w-6 h-6" />
                네, 약 먹었습니다 (복용 완료)
              </button>
              <div className="grid grid-cols-2 gap-2">
                <button
                  type="button"
                  onClick={() => speakKoreanVoice(ringingAlarm.voiceMessage)}
                  className="py-3 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-800 font-bold text-sm flex items-center justify-center gap-1.5"
                >
                  <Volume2 className="w-4 h-4" />
                  목소리 다시 듣기
                </button>
                <button
                  type="button"
                  onClick={() => {
                    window.speechSynthesis?.cancel();
                    setRingingAlarm(null);
                    showToast('5분 뒤에 다시 알려드릴게요.');
                  }}
                  className="py-3 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-600 font-bold text-sm"
                >
                  5분 뒤 다시 알림
                </button>
              </div>
            </div>
          </div>
        </div>
      )}

      {/* ===================================================================== */}
      {/* 모달 2: 119 구급대 / 112 경찰 긴급 신고 확인 모달                      */}
      {/* ===================================================================== */}
      {emergencyModal && (
        <div className="fixed inset-0 z-50 bg-slate-900/80 backdrop-blur-sm flex items-center justify-center p-4">
          <div className="bg-white rounded-3xl max-w-md w-full p-6 sm:p-7 shadow-2xl border-4 border-rose-600 space-y-5">
            <div className="flex items-center justify-between">
              <span className="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-rose-100 text-rose-700 text-xs font-extrabold">
                <Siren className="w-4 h-4" /> 긴급 구조 및 신고 안내
              </span>
              <button
                type="button"
                onClick={() => setEmergencyModal(null)}
                className="p-1.5 rounded-full hover:bg-slate-100 text-slate-500"
              >
                <X className="w-5 h-5" />
              </button>
            </div>

            <div className="text-center">
              <div className="w-16 h-16 rounded-2xl bg-rose-600 text-white flex items-center justify-center mx-auto mb-3 shadow-lg">
                <PhoneCall className="w-9 h-9 animate-pulse" />
              </div>
              <h3 className="text-2xl font-black text-slate-900">
                {emergencyModal.service} ({emergencyModal.title}) 연결
              </h3>
              <p className="text-sm text-slate-600 mt-1">
                통화 연결 시 아래 환자 정보와 현재 위치를 구조대원에게 그대로 말씀해주세요.
              </p>
            </div>

            {/* 신고 시 바로 읽을 수 있는 환자 핵심 브리핑 카드 */}
            <div className="bg-rose-50/80 border border-rose-200 rounded-2xl p-4 space-y-2 text-sm">
              <div className="flex justify-between">
                <span className="font-bold text-slate-500">환자 정보:</span>
                <span className="font-extrabold text-slate-900">{patientProfile.name} ({patientProfile.age}세)</span>
              </div>
              <div className="flex justify-between gap-2">
                <span className="font-bold text-slate-500 shrink-0">보유 질환:</span>
                <span className="font-extrabold text-rose-700 text-right">
                  {patientProfile.conditions.join(', ') || '특이사항 없음'}
                </span>
              </div>
              <div className="flex justify-between gap-2">
                <span className="font-bold text-slate-500 shrink-0">현재 위치:</span>
                <span className="font-extrabold text-slate-900 text-right">{patientLocation.address}</span>
              </div>
            </div>

            <div className="grid grid-cols-2 gap-3">
              <a
                href={`tel:${emergencyModal.service}`}
                onClick={() => {
                  setEmergencyModal(null);
                  showToast(`${emergencyModal.service} 긴급 전화 연결을 시작합니다.`);
                }}
                className="py-4 rounded-2xl bg-rose-600 hover:bg-rose-700 text-white font-extrabold text-lg flex items-center justify-center gap-2 shadow-md"
              >
                <Phone className="w-5 h-5" />
                {emergencyModal.service} 바로 전화
              </a>
              <button
                type="button"
                onClick={() => setEmergencyModal(null)}
                className="py-4 rounded-2xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-base"
              >
                취소
              </button>
            </div>
          </div>
        </div>
      )}

      {/* ===================================================================== */}
      {/* 모달 3: 가족 원터치 전화 연결 화면 오버레이                            */}
      {/* ===================================================================== */}
      {activeCallOverlay && (
        <div className="fixed inset-0 z-50 bg-slate-900/80 backdrop-blur-sm flex items-center justify-center p-4">
          <div className="bg-slate-900 text-white rounded-3xl max-w-sm w-full p-8 shadow-2xl border border-slate-700 text-center space-y-6">
            <div className="inline-block px-3 py-1 rounded-full bg-emerald-500/20 text-emerald-300 text-xs font-bold">
              가족 긴급 안심 통화 연결 중...
            </div>
            <div>
              <div className="w-20 h-20 rounded-full bg-gradient-to-br from-emerald-500 to-teal-600 flex items-center justify-center text-3xl font-black mx-auto mb-3 shadow-lg">
                {activeCallOverlay.relation.slice(0, 2)}
              </div>
              <h3 className="text-2xl font-extrabold">
                {activeCallOverlay.relation} ({activeCallOverlay.name})
              </h3>
              <p className="text-emerald-300 font-mono text-lg mt-1">{activeCallOverlay.phone}</p>
            </div>
            <div className="flex flex-col gap-2.5">
              <a
                href={`tel:${activeCallOverlay.phone}`}
                className="w-full py-3.5 rounded-2xl bg-emerald-600 hover:bg-emerald-500 text-white font-extrabold text-base flex items-center justify-center gap-2"
              >
                <PhoneCall className="w-5 h-5" />
                휴대폰 전화 앱으로 걸기
              </a>
              <button
                type="button"
                onClick={() => setActiveCallOverlay(null)}
                className="w-full py-3.5 rounded-2xl bg-rose-600 hover:bg-rose-700 text-white font-bold text-base"
              >
                통화 종료 / 닫기
              </button>
            </div>
          </div>
        </div>
      )}

      {/* 상단 고정 네비게이션 바 */}
      <header className="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200 shadow-sm">
        <div className="max-w-6xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-3">
          {/* 로고 */}
          <div className="flex items-center gap-2.5">
            <div className="w-10 h-10 rounded-xl bg-gradient-to-br from-emerald-500 to-teal-600 flex items-center justify-center text-white shadow-sm">
              <Heart className="w-6 h-6 fill-white" />
            </div>
            <div>
              <span className="text-xl font-extrabold text-slate-900 tracking-tight">건강핏</span>
              <span className="hidden sm:inline-block ml-2 text-xs font-semibold px-2 py-0.5 rounded-full bg-emerald-100 text-emerald-700">
                보호자 안심 연동
              </span>
            </div>
          </div>

          {/* 실시간 모드 전환 스위치 (환자 모드 <-> 보호자 모드) */}
          <div className="flex items-center bg-slate-100 p-1 rounded-2xl border border-slate-200">
            <button
              type="button"
              onClick={() => setActiveMode('patient')}
              className={`flex items-center gap-2 px-4 py-2 rounded-xl text-sm sm:text-base font-bold transition-all ${
                activeMode === 'patient'
                  ? 'bg-emerald-600 text-white shadow-sm'
                  : 'text-slate-600 hover:text-slate-900'
              }`}
            >
              <User className="w-4 h-4" />
              환자 모드
            </button>
            <button
              type="button"
              onClick={() => setActiveMode('guardian')}
              className={`relative flex items-center gap-2 px-4 py-2 rounded-xl text-sm sm:text-base font-bold transition-all ${
                activeMode === 'guardian'
                  ? 'bg-teal-600 text-white shadow-sm'
                  : 'text-slate-600 hover:text-slate-900'
              }`}
            >
              <Users className="w-4 h-4" />
              보호자 모드
              {activeAlerts.length > 0 && (
                <span className="ml-1 inline-flex items-center justify-center w-5 h-5 text-xs font-extrabold bg-rose-500 text-white rounded-full animate-pulse">
                  {activeAlerts.length}
                </span>
              )}
            </button>
          </div>

          {/* 처음 화면으로 돌아가기 */}
          <button
            type="button"
            onClick={() => setHasOnboarded(false)}
            className="text-sm font-semibold text-slate-500 hover:text-slate-800 px-3 py-2 rounded-xl hover:bg-slate-100 transition-colors flex items-center gap-1.5"
            title="역할 및 이름 다시 설정"
          >
            <LogOut className="w-4 h-4" />
            <span className="hidden md:inline">초기 설정</span>
          </button>
        </div>
      </header>

      {/* ===================================================================== */}
      {/* VIEW A: 환자 모드 (본인 건강 관리 + 질병 선택 + 연결 코드 발급)       */}
      {/* ===================================================================== */}
      {activeMode === 'patient' && (
        <main className="max-w-6xl mx-auto px-4 pt-6 space-y-8">
          {/* 최상단 긴급 119 / 112 SOS & 가족 원터치 빠른 호출 바 */}
          <EmergencyAndFamilyCallSection
            familyContacts={familyContacts}
            showAddContactForm={showAddContactForm}
            setShowAddContactForm={setShowAddContactForm}
            newContactForm={newContactForm}
            setNewContactForm={setNewContactForm}
            handleAddFamilyContact={handleAddFamilyContact}
            onDeleteContact={(id) => {
              setFamilyContacts((prev) => prev.filter((c) => c.id !== id));
              showToast('연락처가 삭제되었습니다.');
            }}
            onEmergencyClick={(service, title) => setEmergencyModal({ service, title })}
            onFamilyCallClick={(contact) => setActiveCallOverlay(contact)}
          />

          {/* 상단 요약 및 보호자 연결 코드 카드 */}
          <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
            {/* 환자 인사말 & 프로필 */}
            <div className="lg:col-span-2 bg-white rounded-3xl p-6 sm:p-7 border border-slate-200/80 shadow-sm flex flex-col justify-between">
              <div>
                <div className="flex flex-wrap items-center justify-between gap-2 mb-3">
                  <span className="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-sm font-bold bg-emerald-50 text-emerald-700 border border-emerald-200">
                    <Sparkles className="w-4 h-4" /> 오늘도 건강한 하루 보내세요!
                  </span>
                  <span className="text-sm font-semibold text-slate-500">
                    {todayObj.getFullYear()}년 {todayObj.getMonth() + 1}월 {todayObj.getDate()}일 ({actualDayName})
                  </span>
                </div>
                <h1 className="text-2xl sm:text-3xl font-extrabold text-slate-900">
                  안녕하세요, <span className="text-emerald-600">{patientProfile.name}</span>님 ({patientProfile.age}세)
                </h1>
                <p className="text-slate-600 text-base mt-2">
                  아래에서 현재 관리 중인 질병을 선택하시면, 맞춤형 건강 수치 기록 카드가 자동으로 구성됩니다.
                </p>
              </div>

              {/* 현재 선택된 질병 태그 요약 */}
              <div className="mt-5 pt-4 border-t border-slate-100 flex flex-wrap items-center gap-2">
                <span className="text-sm font-bold text-slate-500 mr-1">관리 중인 질환:</span>
                {patientProfile.conditions.length === 0 ? (
                  <span className="text-sm text-rose-500 font-semibold">선택된 질병이 없습니다. 아래에서 선택해주세요.</span>
                ) : (
                  patientProfile.conditions.map((cond) => (
                    <span
                      key={cond}
                      className="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-emerald-600 text-white text-sm font-bold shadow-xs"
                    >
                      {cond}
                      <button
                        type="button"
                        onClick={() => toggleCondition(cond)}
                        className="hover:bg-emerald-700 rounded-full p-0.5"
                        aria-label={`${cond} 제거`}
                      >
                        <X className="w-3.5 h-3.5" />
                      </button>
                    </span>
                  ))
                )}
              </div>
            </div>

            {/* 보호자 연동 코드 발급 박스 */}
            <div className="bg-gradient-to-br from-teal-600 to-emerald-700 rounded-3xl p-6 sm:p-7 text-white shadow-md flex flex-col justify-between">
              <div>
                <div className="flex items-center justify-between mb-2">
                  <span className="text-sm font-bold uppercase tracking-wider text-teal-100 flex items-center gap-1.5">
                    <Users className="w-4 h-4" /> 보호자 연결 코드
                  </span>
                  {linkedPatientCode === patientProfile.connectionCode ? (
                    <span className="px-2.5 py-0.5 rounded-full text-xs font-extrabold bg-white text-emerald-700">
                      ● 보호자 연동됨
                    </span>
                  ) : (
                    <span className="px-2.5 py-0.5 rounded-full text-xs font-semibold bg-teal-800/60 text-teal-100">
                      연동 대기중
                    </span>
                  )}
                </div>
                <p className="text-sm text-teal-50">
                  가족(보호자)에게 아래 6자리 코드를 알려주시면 내 건강 수치를 함께 볼 수 있습니다.
                </p>

                {/* 6자리 코드 디스플레이 */}
                <div className="my-4 bg-white/15 backdrop-blur-sm border border-white/25 rounded-2xl py-3.5 px-4 text-center">
                  <span className="text-3xl sm:text-4xl font-mono font-black tracking-[0.2em] text-white select-all">
                    {patientProfile.connectionCode}
                  </span>
                </div>
              </div>

              <div className="grid grid-cols-2 gap-2.5">
                <button
                  type="button"
                  onClick={handleCopyCode}
                  className="py-2.5 px-3 rounded-xl bg-white text-emerald-800 hover:bg-emerald-50 font-bold text-sm flex items-center justify-center gap-1.5 shadow-sm transition-colors"
                >
                  <Copy className="w-4 h-4" />
                  코드 복사
                </button>
                <button
                  type="button"
                  onClick={handleRegenerateCode}
                  className="py-2.5 px-3 rounded-xl bg-teal-800/70 hover:bg-teal-800 text-white border border-teal-400/30 font-bold text-sm flex items-center justify-center gap-1.5 transition-colors"
                >
                  <RefreshCw className="w-4 h-4" />
                  새 코드 발급
                </button>
              </div>
            </div>
          </div>

          {/* ----------------------------------------------------------------- */}
          {/* 신규 섹션: AI 목소리 약 복용 알람 & 환자 실시간 위치 카드          */}
          {/* ----------------------------------------------------------------- */}
          <div className="grid grid-cols-1 lg:grid-cols-12 gap-6">
            {/* 왼쪽(7칸): AI 음성 약 복용 알람 설정 및 목록 */}
            <section className="lg:col-span-7 bg-white rounded-3xl p-6 sm:p-7 border border-slate-200/80 shadow-sm space-y-5">
              <div className="flex flex-wrap items-center justify-between gap-2">
                <div>
                  <h2 className="text-xl font-extrabold text-slate-900 flex items-center gap-2">
                    <Volume2 className="w-6 h-6 text-emerald-600" />
                    AI 목소리 약 복용 알람 설정
                  </h2>
                  <p className="text-sm text-slate-500 mt-0.5">
                    시간이 되면 알림음과 함께 직접 입력한 호칭·문구를 AI 목소리로 읽어줍니다.
                  </p>
                </div>
              </div>

              {/* 새 AI 음성 알람 등록 폼 (여러 창/항목 추가 가능) */}
              <form
                onSubmit={handleAddMedAlarm}
                className="bg-emerald-50/70 border border-emerald-200 rounded-2xl p-4 space-y-3"
              >
                <div className="grid grid-cols-1 sm:grid-cols-3 gap-3">
                  <div className="sm:col-span-2">
                    <label className="block text-xs font-extrabold text-slate-700 mb-1">약 이름 / 복용 안내</label>
                    <input
                      type="text"
                      value={newAlarmForm.medName}
                      onChange={(e) => setNewAlarmForm({ ...newAlarmForm, medName: e.target.value })}
                      placeholder="예: 식후 당뇨약, 아침 혈압약"
                      className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-sm font-bold focus:outline-none focus:ring-2 focus:ring-emerald-500"
                    />
                  </div>
                  <div>
                    <label className="block text-xs font-extrabold text-slate-700 mb-1">알람 시간</label>
                    <input
                      type="time"
                      value={newAlarmForm.time}
                      onChange={(e) => setNewAlarmForm({ ...newAlarmForm, time: e.target.value })}
                      className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-sm font-extrabold focus:outline-none focus:ring-2 focus:ring-emerald-500"
                    />
                  </div>
                </div>

                <div>
                  <div className="flex flex-wrap items-center justify-between gap-1 mb-1">
                    <label className="text-xs font-extrabold text-slate-700">
                      AI 목소리 멘트 직접 입력 (호칭 자유 설정)
                    </label>
                    <div className="flex flex-wrap gap-1">
                      {[
                        '약 먹을 시간입니다 어머님',
                        '약 먹을 시간이에요 공주님',
                        '약 드실 시간입니다 아버님',
                      ].map((preset) => (
                        <button
                          key={preset}
                          type="button"
                          onClick={() => setNewAlarmForm({ ...newAlarmForm, voiceMessage: preset })}
                          className="text-[11px] font-bold px-2 py-0.5 rounded-md bg-white border border-emerald-300 text-emerald-800 hover:bg-emerald-100"
                        >
                          +{preset.split(' ').pop()}
                        </button>
                      ))}
                    </div>
                  </div>
                  <div className="flex flex-col sm:flex-row gap-2">
                    <input
                      type="text"
                      value={newAlarmForm.voiceMessage}
                      onChange={(e) => setNewAlarmForm({ ...newAlarmForm, voiceMessage: e.target.value })}
                      placeholder="예: 약 먹을 시간입니다 어머님, 물과 함께 드세요"
                      className="flex-1 px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-sm font-bold focus:outline-none focus:ring-2 focus:ring-emerald-500"
                    />
                    <button
                      type="button"
                      onClick={() => {
                        playAlarmChime();
                        setTimeout(() => speakKoreanVoice(newAlarmForm.voiceMessage || '약 먹을 시간입니다'), 600);
                      }}
                      className="px-3.5 py-2.5 rounded-xl bg-white border border-emerald-300 text-emerald-800 hover:bg-emerald-100 font-bold text-xs flex items-center justify-center gap-1 shrink-0"
                    >
                      <Volume2 className="w-4 h-4" />
                      미리듣기
                    </button>
                    <button
                      type="submit"
                      className="px-4 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold text-sm flex items-center justify-center gap-1 shrink-0"
                    >
                      <Plus className="w-4 h-4" />
                      알람 추가
                    </button>
                  </div>
                </div>
              </form>

              {/* 등록된 AI 복약 알람 카드 리스트 */}
              <div className="space-y-2.5">
                {medAlarms.map((alarm) => (
                  <div
                    key={alarm.id}
                    className={`p-4 rounded-2xl border transition-all flex flex-col sm:flex-row sm:items-center justify-between gap-3 ${
                      alarm.takenToday
                        ? 'bg-slate-50 border-slate-200'
                        : 'bg-white border-emerald-200 shadow-xs'
                    }`}
                  >
                    <div className="space-y-1">
                      <div className="flex items-center gap-2">
                        <span className="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-lg bg-emerald-100 text-emerald-800 font-mono font-extrabold text-sm">
                          <Clock className="w-3.5 h-3.5" />
                          {alarm.time}
                        </span>
                        <span className="font-extrabold text-slate-900 text-base">{alarm.medName}</span>
                      </div>
                      <p className="text-xs sm:text-sm text-slate-600 font-medium">
                        🗣️ AI 음성: <span className="text-emerald-700 font-bold">“{alarm.voiceMessage}”</span>
                      </p>
                    </div>

                    <div className="flex items-center gap-2 shrink-0">
                      <button
                        type="button"
                        onClick={() => triggerAlarmNow(alarm)}
                        className="px-3 py-2 rounded-xl bg-amber-50 hover:bg-amber-100 text-amber-800 border border-amber-200 text-xs font-extrabold flex items-center gap-1"
                        title="지금 알람음과 AI 목소리 테스트"
                      >
                        <Volume2 className="w-3.5 h-3.5" />
                        알람 테스트
                      </button>
                      <button
                        type="button"
                        onClick={() => toggleAlarmTaken(alarm.id)}
                        className={`px-3 py-2 rounded-xl text-xs font-extrabold border transition-colors ${
                          alarm.takenToday
                            ? 'bg-emerald-600 text-white border-emerald-600'
                            : 'bg-white text-slate-600 border-slate-300 hover:border-emerald-500'
                        }`}
                      >
                        {alarm.takenToday ? '✓ 복용 완료' : '미복용'}
                      </button>
                      <button
                        type="button"
                        onClick={() => {
                          setMedAlarms((prev) => prev.filter((a) => a.id !== alarm.id));
                          showToast('알람이 삭제되었습니다.');
                        }}
                        className="p-2 rounded-xl text-slate-400 hover:text-rose-600 hover:bg-rose-50"
                        aria-label="알람 삭제"
                      >
                        <Trash2 className="w-4 h-4" />
                      </button>
                    </div>
                  </div>
                ))}
              </div>
            </section>

            {/* 오른쪽(5칸): 환자 실시간 위치 확인 및 보호자 공유 카드 */}
            <section className="lg:col-span-5">
              <LiveLocationCard
                patientName={patientProfile.name}
                location={patientLocation}
                onRefresh={handleRefreshLocation}
                isGuardianView={false}
              />
            </section>
          </div>

          {/* ----------------------------------------------------------------- */}
          {/* 섹션 1: 질병 선택 및 '기타' 직접 입력                             */}
          {/* ----------------------------------------------------------------- */}
          <section className="bg-white rounded-3xl p-6 sm:p-7 border border-slate-200/80 shadow-sm">
            <div className="flex flex-wrap items-center justify-between gap-2 mb-5">
              <div>
                <h2 className="text-xl font-extrabold text-slate-900 flex items-center gap-2">
                  <Activity className="w-6 h-6 text-emerald-600" />
                  내 질병 선택하기 (다중 선택 가능)
                </h2>
                <p className="text-sm text-slate-500 mt-1">
                  해당하는 질병을 모두 눌러주세요. 목록에 없다면 <strong>'기타 (+)'</strong>를 눌러 직접 추가할 수 있습니다.
                </p>
              </div>
            </div>

            {/* 질병 선택 카드 그리드 */}
            <div className="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-7 gap-3">
              {PRESET_CONDITIONS.map((item) => {
                const IconComp = item.icon;
                const isSelected = patientProfile.conditions.includes(item.name);
                return (
                  <button
                    key={item.id}
                    type="button"
                    onClick={() => toggleCondition(item.name)}
                    className={`p-4 rounded-2xl border-2 text-left transition-all flex flex-col justify-between min-h-[116px] ${
                      isSelected
                        ? 'border-emerald-600 bg-emerald-50/80 shadow-sm ring-2 ring-emerald-200'
                        : 'border-slate-200 bg-white hover:border-emerald-300 hover:bg-slate-50'
                    }`}
                  >
                    <div className="flex items-center justify-between w-full mb-2">
                      <div
                        className={`p-2 rounded-xl ${
                          isSelected ? 'bg-emerald-600 text-white' : 'bg-slate-100 text-slate-600'
                        }`}
                      >
                        <IconComp className="w-5 h-5" />
                      </div>
                      {isSelected && (
                        <span className="w-6 h-6 rounded-full bg-emerald-600 text-white flex items-center justify-center">
                          <Check className="w-4 h-4 stroke-[3]" />
                        </span>
                      )}
                    </div>
                    <div>
                      <div className="font-extrabold text-base text-slate-900">{item.name}</div>
                      <div className="text-xs text-slate-500 mt-0.5 line-clamp-1">{item.desc}</div>
                    </div>
                  </button>
                );
              })}

              {/* '기타 (+)' 직접 입력 트리거 버튼 */}
              <button
                type="button"
                onClick={() => setShowCustomInput((prev) => !prev)}
                className={`p-4 rounded-2xl border-2 border-dashed text-left transition-all flex flex-col justify-between min-h-[116px] ${
                  showCustomInput
                    ? 'border-teal-600 bg-teal-50 text-teal-800'
                    : 'border-slate-300 bg-slate-50/60 hover:border-teal-500 hover:bg-teal-50/40 text-slate-700'
                }`}
              >
                <div className="p-2 rounded-xl bg-white border border-slate-200 w-fit text-teal-600">
                  <Plus className="w-5 h-5 stroke-[2.5]" />
                </div>
                <div>
                  <div className="font-extrabold text-base">기타 (+)</div>
                  <div className="text-xs text-slate-500 mt-0.5">질병명 직접 입력</div>
                </div>
              </button>
            </div>

            {/* '기타' 질병 직접 입력 폼 */}
            {showCustomInput && (
              <form
                onSubmit={handleAddCustomCondition}
                className="mt-4 p-4 rounded-2xl bg-teal-50/80 border border-teal-200 flex flex-col sm:flex-row items-stretch sm:items-center gap-3"
              >
                <input
                  type="text"
                  value={customConditionText}
                  onChange={(e) => setCustomConditionText(e.target.value)}
                  placeholder="예: 고지혈증, 갑상선기능저하증, 부정맥 등 직접 입력"
                  className="flex-1 px-4 py-3 rounded-xl border border-teal-300 bg-white text-base font-medium focus:outline-none focus:ring-2 focus:ring-teal-500"
                  autoFocus
                />
                <div className="flex gap-2">
                  <button
                    type="submit"
                    className="flex-1 sm:flex-none px-6 py-3 rounded-xl bg-teal-600 hover:bg-teal-700 text-white font-bold text-base transition-colors"
                  >
                    추가하기
                  </button>
                  <button
                    type="button"
                    onClick={() => setShowCustomInput(false)}
                    className="px-4 py-3 rounded-xl bg-white border border-slate-300 text-slate-600 hover:bg-slate-100 font-bold text-base"
                  >
                    취소
                  </button>
                </div>
              </form>
            )}

            {/* 직접 입력된 기타 질병 태그 목록 */}
            {otherCustomConditions.length > 0 && (
              <div className="mt-4 pt-4 border-t border-slate-100 flex flex-wrap items-center gap-2">
                <span className="text-xs font-bold text-teal-700 bg-teal-50 px-2.5 py-1 rounded-lg">
                  직접 추가한 질병:
                </span>
                {otherCustomConditions.map((custom) => (
                  <span
                    key={custom}
                    className="inline-flex items-center gap-1.5 px-3.5 py-1.5 rounded-xl bg-teal-100 text-teal-900 border border-teal-300 text-sm font-bold"
                  >
                    {custom}
                    <button
                      type="button"
                      onClick={() => toggleCondition(custom)}
                      className="text-teal-700 hover:text-rose-600"
                    >
                      <X className="w-4 h-4" />
                    </button>
                  </span>
                ))}
              </div>
            )}
          </section>

          {/* ----------------------------------------------------------------- */}
          {/* 섹션 2: 선택된 질병별 맞춤형 건강 수치 입력 카드                  */}
          {/* ----------------------------------------------------------------- */}
          <section className="space-y-4">
            <h2 className="text-xl font-extrabold text-slate-900 flex items-center gap-2 px-1">
              <FileText className="w-6 h-6 text-emerald-600" />
              오늘의 맞춤형 건강 수치 기록
            </h2>

            <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
              {/* 1) 혈압 및 맥박 카드 (고혈압 / 간 질환) */}
              {showBPModule && (
                <div className="bg-white rounded-3xl p-6 border border-slate-200/80 shadow-sm flex flex-col justify-between">
                  <div>
                    <div className="flex items-center justify-between mb-4">
                      <div className="flex items-center gap-2.5">
                        <div className="p-2.5 rounded-xl bg-rose-100 text-rose-600">
                          <Heart className="w-6 h-6" />
                        </div>
                        <div>
                          <h3 className="text-lg font-extrabold text-slate-900">혈압 및 맥박 측정</h3>
                          <p className="text-xs text-slate-500">고혈압 및 간 순환 관리 필수 지표</p>
                        </div>
                      </div>
                      <span
                        className={`px-3 py-1 rounded-full text-xs font-extrabold border ${
                          evaluateBP(bpForm.sys, bpForm.dia).color
                        }`}
                      >
                        {evaluateBP(bpForm.sys, bpForm.dia).label}
                      </span>
                    </div>

                    <div className="grid grid-cols-3 gap-3 my-4">
                      <div>
                        <label className="block text-xs font-bold text-slate-600 mb-1">수축기 (최고)</label>
                        <input
                          type="number"
                          value={bpForm.sys}
                          onChange={(e) => setBpForm({ ...bpForm, sys: e.target.value })}
                          className="w-full px-3 py-3 rounded-xl border border-slate-300 text-lg font-extrabold text-center focus:ring-2 focus:ring-emerald-500 focus:outline-none"
                        />
                        <span className="block text-[11px] text-center text-slate-400 mt-1">mmHg</span>
                      </div>
                      <div>
                        <label className="block text-xs font-bold text-slate-600 mb-1">이완기 (최저)</label>
                        <input
                          type="number"
                          value={bpForm.dia}
                          onChange={(e) => setBpForm({ ...bpForm, dia: e.target.value })}
                          className="w-full px-3 py-3 rounded-xl border border-slate-300 text-lg font-extrabold text-center focus:ring-2 focus:ring-emerald-500 focus:outline-none"
                        />
                        <span className="block text-[11px] text-center text-slate-400 mt-1">mmHg</span>
                      </div>
                      <div>
                        <label className="block text-xs font-bold text-slate-600 mb-1">맥박수</label>
                        <input
                          type="number"
                          value={bpForm.pulse}
                          onChange={(e) => setBpForm({ ...bpForm, pulse: e.target.value })}
                          className="w-full px-3 py-3 rounded-xl border border-slate-300 text-lg font-extrabold text-center focus:ring-2 focus:ring-emerald-500 focus:outline-none"
                        />
                        <span className="block text-[11px] text-center text-slate-400 mt-1">회/분</span>
                      </div>
                    </div>
                  </div>

                  <button
                    type="button"
                    onClick={() =>
                      updateTodayHistory({
                        sys: Number(bpForm.sys),
                        dia: Number(bpForm.dia),
                        pulse: Number(bpForm.pulse),
                      })
                    }
                    className="w-full py-3 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-base transition-colors"
                  >
                    혈압 수치 저장하기
                  </button>
                </div>
              )}

              {/* 2) 간 수치 및 컨디션 카드 (간 질환) */}
              {showLiverModule && (
                <div className="bg-white rounded-3xl p-6 border border-slate-200/80 shadow-sm flex flex-col justify-between">
                  <div>
                    <div className="flex items-center justify-between mb-4">
                      <div className="flex items-center gap-2.5">
                        <div className="p-2.5 rounded-xl bg-amber-100 text-amber-700">
                          <ShieldCheck className="w-6 h-6" />
                        </div>
                        <div>
                          <h3 className="text-lg font-extrabold text-slate-900">간 수치 및 컨디션</h3>
                          <p className="text-xs text-slate-500">AST/ALT 간 효소 수치 및 피로도</p>
                        </div>
                      </div>
                      <span
                        className={`px-3 py-1 rounded-full text-xs font-extrabold border ${
                          evaluateLiver(liverForm.ast, liverForm.alt, liverForm.jaundice).color
                        }`}
                      >
                        {evaluateLiver(liverForm.ast, liverForm.alt, liverForm.jaundice).label}
                      </span>
                    </div>

                    <div className="grid grid-cols-2 gap-3 mb-3">
                      <div>
                        <label className="block text-xs font-bold text-slate-600 mb-1">AST (GOT) 수치</label>
                        <input
                          type="number"
                          value={liverForm.ast}
                          onChange={(e) => setLiverForm({ ...liverForm, ast: e.target.value })}
                          className="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-lg font-extrabold text-center focus:ring-2 focus:ring-emerald-500 focus:outline-none"
                        />
                        <span className="block text-[11px] text-center text-slate-400 mt-0.5">정상: 0~40 IU/L</span>
                      </div>
                      <div>
                        <label className="block text-xs font-bold text-slate-600 mb-1">ALT (GPT) 수치</label>
                        <input
                          type="number"
                          value={liverForm.alt}
                          onChange={(e) => setLiverForm({ ...liverForm, alt: e.target.value })}
                          className="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-lg font-extrabold text-center focus:ring-2 focus:ring-emerald-500 focus:outline-none"
                        />
                        <span className="block text-[11px] text-center text-slate-400 mt-0.5">정상: 0~40 IU/L</span>
                      </div>
                    </div>

                    <div className="flex flex-wrap items-center justify-between gap-2 mb-4 bg-slate-50 p-3 rounded-xl">
                      <div className="flex items-center gap-1.5">
                        <span className="text-xs font-bold text-slate-600">피로도:</span>
                        {['좋음', '보통', '피곤함'].map((lvl) => (
                          <button
                            key={lvl}
                            type="button"
                            onClick={() => setLiverForm({ ...liverForm, fatigue: lvl })}
                            className={`px-2.5 py-1 rounded-lg text-xs font-bold ${
                              liverForm.fatigue === lvl
                                ? 'bg-amber-600 text-white'
                                : 'bg-white border border-slate-200 text-slate-600'
                            }`}
                          >
                            {lvl}
                          </button>
                        ))}
                      </div>
                      <label className="flex items-center gap-1.5 text-xs font-bold text-slate-700 cursor-pointer">
                        <input
                          type="checkbox"
                          checked={liverForm.jaundice}
                          onChange={(e) => setLiverForm({ ...liverForm, jaundice: e.target.checked })}
                          className="w-4 h-4 accent-rose-600 rounded"
                        />
                        황달/부종 증상 있음
                      </label>
                    </div>
                  </div>

                  <button
                    type="button"
                    onClick={() =>
                      updateTodayHistory({
                        ast: Number(liverForm.ast),
                        alt: Number(liverForm.alt),
                        fatigue: liverForm.fatigue,
                      })
                    }
                    className="w-full py-3 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-base transition-colors"
                  >
                    간 수치 및 상태 저장
                  </button>
                </div>
              )}

              {/* 3) 치매 인지 및 복약/안전 체크 카드 (치매) */}
              {showDementiaModule && (
                <div className="bg-white rounded-3xl p-6 border border-slate-200/80 shadow-sm flex flex-col justify-between">
                  <div>
                    <div className="flex items-center justify-between mb-4">
                      <div className="flex items-center gap-2.5">
                        <div className="p-2.5 rounded-xl bg-purple-100 text-purple-700">
                          <Brain className="w-6 h-6" />
                        </div>
                        <div>
                          <h3 className="text-lg font-extrabold text-slate-900">치매 인지 및 복약 체크</h3>
                          <p className="text-xs text-slate-500">오늘의 요일 퀴즈와 약 복용 확인</p>
                        </div>
                      </div>
                      <span
                        className={`px-3 py-1 rounded-full text-xs font-extrabold border ${
                          dementiaCheck.quizSolved && dementiaCheck.medMorning
                            ? 'text-emerald-600 bg-emerald-50 border-emerald-200'
                            : 'text-amber-600 bg-amber-50 border-amber-200'
                        }`}
                      >
                        {dementiaCheck.quizSolved && dementiaCheck.medMorning ? '양호' : '확인 필요'}
                      </span>
                    </div>

                    {/* 오늘 요일 인지 퀴즈 */}
                    <div className="mb-4 bg-purple-50/70 p-3.5 rounded-2xl border border-purple-100">
                      <div className="text-sm font-bold text-purple-950 mb-2 flex items-center gap-1.5">
                        <Calendar className="w-4 h-4 text-purple-600" />
                        오늘 날짜 퀴즈: 오늘은 무슨 요일인가요?
                      </div>
                      <div className="grid grid-cols-7 gap-1">
                        {daysOfWeek.map((day) => {
                          const shortDay = day.replace('요일', '');
                          const isPicked = dementiaCheck.selectedDay === day;
                          return (
                            <button
                              key={day}
                              type="button"
                              onClick={() => {
                                const correct = day === actualDayName;
                                setDementiaCheck((prev) => ({
                                  ...prev,
                                  selectedDay: day,
                                  quizSolved: correct,
                                }));
                                updateTodayHistory({ cognitiveScore: correct ? 100 : 50 });
                              }}
                              className={`py-2 rounded-lg text-sm font-extrabold transition-all ${
                                isPicked
                                  ? day === actualDayName
                                    ? 'bg-emerald-600 text-white shadow-xs'
                                    : 'bg-rose-500 text-white'
                                  : 'bg-white text-slate-700 border border-slate-200 hover:bg-purple-100'
                              }`}
                            >
                              {shortDay}
                            </button>
                          );
                        })}
                      </div>
                    </div>

                    {/* 복약 및 안전 상태 */}
                    <div className="grid grid-cols-2 gap-2.5 mb-4">
                      <button
                        type="button"
                        onClick={() => {
                          const nextVal = !dementiaCheck.medMorning;
                          setDementiaCheck((prev) => ({ ...prev, medMorning: nextVal }));
                          updateTodayHistory({ medTaken: nextVal });
                        }}
                        className={`p-3 rounded-xl border-2 font-bold text-sm flex items-center justify-center gap-2 transition-all ${
                          dementiaCheck.medMorning
                            ? 'border-emerald-600 bg-emerald-50 text-emerald-800'
                            : 'border-slate-200 bg-white text-slate-500'
                        }`}
                      >
                        <Pill className="w-4 h-4" />
                        아침 약 {dementiaCheck.medMorning ? '복용 완료' : '미복용'}
                      </button>

                      <button
                        type="button"
                        onClick={() =>
                          setDementiaCheck((prev) => ({ ...prev, medEvening: !prev.medEvening }))
                        }
                        className={`p-3 rounded-xl border-2 font-bold text-sm flex items-center justify-center gap-2 transition-all ${
                          dementiaCheck.medEvening
                            ? 'border-emerald-600 bg-emerald-50 text-emerald-800'
                            : 'border-slate-200 bg-white text-slate-500'
                        }`}
                      >
                        <Pill className="w-4 h-4" />
                        저녁 약 {dementiaCheck.medEvening ? '복용 완료' : '미복용'}
                      </button>
                    </div>
                  </div>

                  <div>
                    <label className="block text-xs font-bold text-slate-600 mb-1">현재 위치 / 안전 상태</label>
                    <select
                      value={dementiaCheck.safetyStatus}
                      onChange={(e) => {
                        setDementiaCheck({ ...dementiaCheck, safetyStatus: e.target.value });
                        showToast('안전 상태가 보호자에게 공유되었습니다.');
                      }}
                      className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-sm font-bold text-slate-800 focus:outline-none focus:ring-2 focus:ring-emerald-500"
                    >
                      <option value="집 안에서 안전하게 휴식 중">🏠 집 안에서 안전하게 휴식 중</option>
                      <option value="보호자와 함께 외출 중">🚶 보호자와 함께 외출 중</option>
                      <option value="병원/복지관 방문 중">🏥 병원/복지관 방문 중</option>
                    </select>
                  </div>
                </div>
              )}

              {/* 4) 혈당 측정 카드 (당뇨 / 소아당뇨) */}
              {showGlucoseModule && (
                <div className="bg-white rounded-3xl p-6 border border-slate-200/80 shadow-sm flex flex-col justify-between">
                  <div>
                    <div className="flex items-center justify-between mb-4">
                      <div className="flex items-center gap-2.5">
                        <div className="p-2.5 rounded-xl bg-blue-100 text-blue-600">
                          <Droplet className="w-6 h-6" />
                        </div>
                        <div>
                          <h3 className="text-lg font-extrabold text-slate-900">
                            혈당 기록 {hasCondition('소아당뇨') && '(소아당뇨 관리)'}
                          </h3>
                          <p className="text-xs text-slate-500">공복 및 식후 2시간 혈당 체크</p>
                        </div>
                      </div>
                      <span
                        className={`px-3 py-1 rounded-full text-xs font-extrabold border ${
                          evaluateGlucose(glucoseForm.value, glucoseForm.type).color
                        }`}
                      >
                        {evaluateGlucose(glucoseForm.value, glucoseForm.type).label}
                      </span>
                    </div>

                    <div className="flex gap-2 mb-3">
                      {['공복', '식후 2시간'].map((t) => (
                        <button
                          key={t}
                          type="button"
                          onClick={() => setGlucoseForm({ ...glucoseForm, type: t })}
                          className={`flex-1 py-2 rounded-xl text-sm font-bold border ${
                            glucoseForm.type === t
                              ? 'bg-blue-600 text-white border-blue-600'
                              : 'bg-slate-50 text-slate-600 border-slate-200'
                          }`}
                        >
                          {t}
                        </button>
                      ))}
                    </div>

                    <div className="mb-4">
                      <label className="block text-xs font-bold text-slate-600 mb-1">혈당 수치 (mg/dL)</label>
                      <input
                        type="number"
                        value={glucoseForm.value}
                        onChange={(e) => setGlucoseForm({ ...glucoseForm, value: e.target.value })}
                        className="w-full px-4 py-3 rounded-xl border border-slate-300 text-2xl font-extrabold text-center focus:ring-2 focus:ring-blue-500 focus:outline-none"
                      />
                    </div>
                  </div>

                  <button
                    type="button"
                    onClick={() => updateTodayHistory({ glucose: Number(glucoseForm.value) })}
                    className="w-full py-3 rounded-xl bg-blue-600 hover:bg-blue-700 text-white font-bold text-base transition-colors"
                  >
                    혈당 수치 저장하기
                  </button>
                </div>
              )}

              {/* 5) 천식 호흡 상태 카드 (천식) */}
              {showAsthmaModule && (
                <div className="bg-white rounded-3xl p-6 border border-slate-200/80 shadow-sm flex flex-col justify-between">
                  <div>
                    <div className="flex items-center justify-between mb-4">
                      <div className="flex items-center gap-2.5">
                        <div className="p-2.5 rounded-xl bg-teal-100 text-teal-700">
                          <Wind className="w-6 h-6" />
                        </div>
                        <div>
                          <h3 className="text-lg font-extrabold text-slate-900">천식 호흡 및 흡입기</h3>
                          <p className="text-xs text-slate-500">최대호기유속(PEF) 및 호흡 편안함</p>
                        </div>
                      </div>
                      <span
                        className={`px-3 py-1 rounded-full text-xs font-extrabold border ${
                          evaluateAsthma(asthmaForm.pef, asthmaForm.comfort).color
                        }`}
                      >
                        {evaluateAsthma(asthmaForm.pef, asthmaForm.comfort).label}
                      </span>
                    </div>

                    <div className="grid grid-cols-2 gap-3 mb-3">
                      <div>
                        <label className="block text-xs font-bold text-slate-600 mb-1">최대호기유속 (PEF)</label>
                        <input
                          type="number"
                          value={asthmaForm.pef}
                          onChange={(e) => setAsthmaForm({ ...asthmaForm, pef: e.target.value })}
                          className="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-lg font-extrabold text-center focus:ring-2 focus:ring-teal-500 focus:outline-none"
                        />
                        <span className="block text-[11px] text-center text-slate-400 mt-0.5">단위: L/min</span>
                      </div>
                      <div>
                        <label className="block text-xs font-bold text-slate-600 mb-1">오늘 호흡 느낌</label>
                        <select
                          value={asthmaForm.comfort}
                          onChange={(e) => setAsthmaForm({ ...asthmaForm, comfort: e.target.value })}
                          className="w-full px-3 py-3 rounded-xl border border-slate-300 text-sm font-bold bg-white"
                        >
                          <option value="편안함">😊 편안함</option>
                          <option value="약간 답답함">😐 약간 답답함</option>
                          <option value="답답함/쌕쌕거림">⚠️ 답답함/쌕쌕거림</option>
                        </select>
                      </div>
                    </div>

                    <label className="flex items-center gap-2 p-3 rounded-xl bg-slate-50 text-sm font-bold text-slate-700 mb-4 cursor-pointer">
                      <input
                        type="checkbox"
                        checked={asthmaForm.inhalerUsed}
                        onChange={(e) => setAsthmaForm({ ...asthmaForm, inhalerUsed: e.target.checked })}
                        className="w-4 h-4 accent-teal-600 rounded"
                      />
                      오늘 증상 완화제(흡입기)를 사용했습니다
                    </label>
                  </div>

                  <button
                    type="button"
                    onClick={() => updateTodayHistory({ pef: Number(asthmaForm.pef) })}
                    className="w-full py-3 rounded-xl bg-teal-600 hover:bg-teal-700 text-white font-bold text-base transition-colors"
                  >
                    호흡 상태 저장하기
                  </button>
                </div>
              )}

              {/* 6) 오늘의 활동량(걸음 수 및 만보) 건강 기록 카드 (모든 환자 기본 제공) */}
              {(() => {
                const todaySteps = todayMetrics.steps ?? 0;
                const distanceKm = ((todaySteps * 0.7) / 1000).toFixed(2);
                const caloriesKcal = Math.round(todaySteps * 0.035);
                const progressPercent = Math.min(100, Math.round((todaySteps / Math.max(1, dailyStepGoal)) * 100));
                const activityStatus = evaluateActivity(todaySteps, dailyStepGoal);

                return (
                  <div className="md:col-span-2 bg-white rounded-3xl p-6 sm:p-7 border border-slate-200/80 shadow-sm space-y-5">
                    <div className="flex flex-wrap items-center justify-between gap-3">
                      <div className="flex items-center gap-3">
                        <div className="p-3 rounded-2xl bg-emerald-100 text-emerald-700">
                          <Footprints className="w-7 h-7" />
                        </div>
                        <div>
                          <h3 className="text-lg sm:text-xl font-extrabold text-slate-900">
                            오늘의 활동량 (걸음 수 · 만보 기록)
                          </h3>
                          <p className="text-xs sm:text-sm text-slate-500">
                            오늘 걸으신 걸음 수를 눌러 기록하면 이동 거리와 칼로리가 자동 계산되어 보호자에게 공유됩니다.
                          </p>
                        </div>
                      </div>
                      <span className={`px-3.5 py-1.5 rounded-full text-xs sm:text-sm font-extrabold border ${activityStatus.color}`}>
                        {activityStatus.label}
                      </span>
                    </div>

                    {/* 핵심 걸음 수 · 만보 표기 · 거리 · 칼로리 요약 박스 */}
                    <div className="grid grid-cols-1 sm:grid-cols-3 gap-4">
                      <div className="p-4 rounded-2xl bg-gradient-to-br from-emerald-50 to-teal-50 border border-emerald-200/80">
                        <div className="text-xs font-extrabold text-emerald-800 mb-1">오늘 누적 걸음 수</div>
                        <div className="flex items-baseline gap-2 flex-wrap">
                          <span className="text-3xl font-black text-slate-900">
                            {todaySteps.toLocaleString()}
                            <span className="text-base font-bold text-slate-600 ml-0.5">보</span>
                          </span>
                          <span className="px-2.5 py-0.5 rounded-lg bg-emerald-600 text-white text-sm font-extrabold">
                            {formatManBo(todaySteps)}
                          </span>
                        </div>
                      </div>

                      <div className="p-4 rounded-2xl bg-slate-50 border border-slate-200/80 flex items-center justify-between">
                        <div>
                          <div className="text-xs font-bold text-slate-500 mb-1">추정 이동 거리</div>
                          <div className="text-2xl font-black text-slate-900">
                            {distanceKm} <span className="text-sm font-bold text-slate-500">km</span>
                          </div>
                        </div>
                        <div className="p-2.5 rounded-xl bg-sky-100 text-sky-600">
                          <Navigation className="w-5 h-5" />
                        </div>
                      </div>

                      <div className="p-4 rounded-2xl bg-slate-50 border border-slate-200/80 flex items-center justify-between">
                        <div>
                          <div className="text-xs font-bold text-slate-500 mb-1">활동 소모 칼로리</div>
                          <div className="text-2xl font-black text-slate-900">
                            {caloriesKcal.toLocaleString()} <span className="text-sm font-bold text-slate-500">kcal</span>
                          </div>
                        </div>
                        <div className="p-2.5 rounded-xl bg-amber-100 text-amber-600">
                          <Flame className="w-5 h-5" />
                        </div>
                      </div>
                    </div>

                    {/* 일일 목표 진행률 프로그레스 바 & 목표 수정 */}
                    <div className="bg-slate-50 p-4 rounded-2xl border border-slate-200/70 space-y-2.5">
                      <div className="flex flex-wrap items-center justify-between gap-2 text-sm">
                        <div className="font-extrabold text-slate-800 flex items-center gap-1.5">
                          <Award className="w-4 h-4 text-emerald-600" />
                          일일 목표 ({dailyStepGoal.toLocaleString()}보 / {formatManBo(dailyStepGoal)}) 대비{' '}
                          <span className="text-emerald-700">{progressPercent}% 달성</span>
                        </div>

                        {!isEditingStepGoal ? (
                          <button
                            type="button"
                            onClick={() => setIsEditingStepGoal(true)}
                            className="text-xs font-bold text-slate-600 hover:text-emerald-700 bg-white px-2.5 py-1 rounded-lg border border-slate-200 flex items-center gap-1"
                          >
                            <Edit3 className="w-3.5 h-3.5" />
                            목표 걸음 수정
                          </button>
                        ) : (
                          <div className="flex items-center gap-1.5">
                            <input
                              type="number"
                              min="500"
                              step="500"
                              value={dailyStepGoal}
                              onChange={(e) => setDailyStepGoal(Math.max(500, Number(e.target.value)))}
                              className="w-28 px-2.5 py-1 rounded-lg border border-emerald-400 bg-white text-xs font-extrabold text-right"
                            />
                            <button
                              type="button"
                              onClick={() => {
                                setIsEditingStepGoal(false);
                                showToast(`일일 목표가 ${dailyStepGoal.toLocaleString()}보로 설정되었습니다.`);
                              }}
                              className="px-2.5 py-1 rounded-lg bg-emerald-600 text-white text-xs font-bold"
                            >
                              완료
                            </button>
                          </div>
                        )}
                      </div>

                      <div className="w-full h-3.5 bg-slate-200 rounded-full overflow-hidden">
                        <div
                          className="h-full bg-gradient-to-r from-emerald-500 to-teal-500 rounded-full transition-all duration-500"
                          style={{ width: `${progressPercent}%` }}
                        />
                      </div>
                    </div>

                    {/* 원터치 간편 걸음 수 추가 버튼 & 직접 입력 */}
                    <div className="flex flex-col lg:flex-row lg:items-center justify-between gap-3 pt-1">
                      <div className="flex flex-wrap items-center gap-2">
                        <span className="text-xs font-extrabold text-slate-500 mr-1">간편 추가:</span>
                        {[
                          { label: '+500보', delta: 500 },
                          { label: '+1,000보', delta: 1000 },
                          { label: '+5,000보', delta: 5000 },
                          { label: '+10,000보 (1만보)', delta: 10000 },
                        ].map((btn) => (
                          <button
                            key={btn.delta}
                            type="button"
                            onClick={() => handleAddSteps(btn.delta)}
                            className="px-3.5 py-2.5 rounded-xl bg-emerald-50 hover:bg-emerald-600 text-emerald-800 hover:text-white border border-emerald-200 font-extrabold text-xs sm:text-sm transition-colors"
                          >
                            {btn.label}
                          </button>
                        ))}
                      </div>

                      <form onSubmit={handleSetCustomSteps} className="flex items-center gap-2">
                        <input
                          type="number"
                          min="0"
                          value={customStepInput}
                          onChange={(e) => setCustomStepInput(e.target.value)}
                          placeholder="오늘 총 걸음 수 직접 입력"
                          className="w-44 sm:w-48 px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-emerald-500"
                        />
                        <button
                          type="submit"
                          className="px-4 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold text-sm shrink-0 transition-colors"
                        >
                          활동량 기록
                        </button>
                      </form>
                    </div>
                  </div>
                );
              })()}
            </div>
          </section>

          {/* ----------------------------------------------------------------- */}
          {/* 섹션 3: 최근 7일 건강 추이 차트                                   */}
          {/* ----------------------------------------------------------------- */}
          <HealthTrendChartSection
            healthHistory={healthHistory}
            activeChartMetric={activeChartMetric}
            setActiveChartMetric={setActiveChartMetric}
          />
        </main>
      )}

      {/* ===================================================================== */}
      {/* VIEW B: 보호자 모드 (연결 코드 입력 + 연동된 환자 실시간 모니터링)    */}
      {/* ===================================================================== */}
      {activeMode === 'guardian' && (
        <main className="max-w-6xl mx-auto px-4 pt-6 space-y-8">
          {/* 보호자 화면 상단에도 긴급 119/112 및 가족 원터치 전화 배치 */}
          <EmergencyAndFamilyCallSection
            familyContacts={familyContacts}
            showAddContactForm={showAddContactForm}
            setShowAddContactForm={setShowAddContactForm}
            newContactForm={newContactForm}
            setNewContactForm={setNewContactForm}
            handleAddFamilyContact={handleAddFamilyContact}
            onDeleteContact={(id) => {
              setFamilyContacts((prev) => prev.filter((c) => c.id !== id));
              showToast('연락처가 삭제되었습니다.');
            }}
            onEmergencyClick={(service, title) => setEmergencyModal({ service, title })}
            onFamilyCallClick={(contact) => setActiveCallOverlay(contact)}
          />

          {/* 보호자 연동 헤더 카드 */}
          <section className="bg-white rounded-3xl p-6 sm:p-8 border border-slate-200 shadow-sm">
            <div className="flex flex-col lg:flex-row lg:items-center justify-between gap-6">
              <div>
                <span className="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-extrabold bg-teal-50 text-teal-700 border border-teal-200 mb-2">
                  <ShieldCheck className="w-4 h-4" /> 보호자 전용 안심 대시보드
                </span>
                <h1 className="text-2xl sm:text-3xl font-extrabold text-slate-900">
                  가족 건강 실시간 모니터링
                </h1>
                <p className="text-slate-600 text-base mt-1">
                  환자 앱에 표시된 6자리 연결 코드를 입력하면 혈압, 간 수치, 치매 인지 상태 등을 실시간으로 확인할 수 있습니다.
                </p>
              </div>

              {/* 연결 코드 입력 폼 */}
              <div className="bg-slate-50 p-4 sm:p-5 rounded-2xl border border-slate-200 w-full lg:w-auto lg:min-w-[400px]">
                <label className="block text-xs font-extrabold text-slate-600 uppercase tracking-wider mb-2">
                  환자 연결 코드 (6자리)
                </label>
                <div className="flex gap-2">
                  <input
                    type="text"
                    maxLength={6}
                    value={guardianInputCode}
                    onChange={(e) => setGuardianInputCode(e.target.value.toUpperCase())}
                    placeholder="예: HF8492"
                    className="flex-1 px-4 py-3 rounded-xl border border-slate-300 bg-white font-mono text-lg font-extrabold tracking-widest uppercase focus:outline-none focus:ring-2 focus:ring-teal-600"
                  />
                  <button
                    type="button"
                    onClick={() => handleConnectGuardian()}
                    className="px-5 py-3 rounded-xl bg-teal-600 hover:bg-teal-700 text-white font-extrabold text-base transition-colors shrink-0"
                  >
                    연동하기
                  </button>
                </div>

                {/* 테스트 및 시연용 원클릭 편의 버튼 */}
                <div className="mt-3 flex items-center justify-between gap-2">
                  <button
                    type="button"
                    onClick={() => handleConnectGuardian(patientProfile.connectionCode)}
                    className="text-xs font-bold text-emerald-700 hover:text-emerald-800 bg-emerald-100/80 hover:bg-emerald-100 px-3 py-1.5 rounded-lg transition-colors flex items-center gap-1"
                  >
                    <Sparkles className="w-3.5 h-3.5" />
                    테스트 코드({patientProfile.connectionCode})로 즉시 연동
                  </button>
                  {linkedPatientCode && (
                    <span className="text-xs font-extrabold text-emerald-600 flex items-center gap-1">
                      <CheckCircle2 className="w-3.5 h-3.5" /> 연동 완료
                    </span>
                  )}
                </div>

                {guardianAlertMsg && (
                  <p className="mt-2 text-xs font-bold text-rose-600">{guardianAlertMsg}</p>
                )}
              </div>
            </div>
          </section>

          {/* 연동 전 안내 화면 vs 연동 후 환자 데이터 대시보드 */}
          {linkedPatientCode !== patientProfile.connectionCode ? (
            <div className="bg-white rounded-3xl p-12 text-center border border-dashed border-slate-300 space-y-4">
              <div className="w-16 h-16 rounded-2xl bg-teal-50 text-teal-600 flex items-center justify-center mx-auto">
                <Users className="w-8 h-8" />
              </div>
              <h2 className="text-xl font-extrabold text-slate-800">아직 연동된 환자가 없습니다</h2>
              <p className="text-slate-500 max-w-md mx-auto text-base">
                상단 입력창에 환자의 6자리 연결 코드를 입력하시거나,{' '}
                <strong className="text-emerald-700">'테스트 코드로 즉시 연동'</strong> 버튼을 눌러 연동 화면을 확인해보세요.
              </p>
            </div>
          ) : (
            <div className="space-y-6">
              {/* 위험 수치 경고 알림 배너 (위험 수치 발생 시 강조 표시) */}
              {activeAlerts.length > 0 && (
                <div className="bg-rose-50 border-2 border-rose-300 rounded-3xl p-5 sm:p-6 shadow-sm">
                  <div className="flex items-center gap-2.5 text-rose-700 font-extrabold text-lg mb-3">
                    <Bell className="w-6 h-6 fill-rose-600 text-rose-600 animate-bounce" />
                    보호자 확인 필요 알림 ({activeAlerts.length}건)
                  </div>
                  <div className="grid grid-cols-1 md:grid-cols-2 gap-3">
                    {activeAlerts.map((al, idx) => (
                      <div key={idx} className="bg-white p-4 rounded-2xl border border-rose-200 flex items-start gap-3">
                        <AlertTriangle className="w-5 h-5 text-rose-600 shrink-0 mt-0.5" />
                        <div>
                          <div className="font-extrabold text-rose-900 text-sm">{al.title}</div>
                          <div className="text-xs text-slate-600 mt-0.5">{al.desc}</div>
                        </div>
                      </div>
                    ))}
                  </div>
                </div>
              )}

              {/* 연동된 환자 요약 프로필 바 */}
              <div className="bg-gradient-to-r from-slate-800 to-slate-900 text-white rounded-3xl p-6 flex flex-wrap items-center justify-between gap-4 shadow-md">
                <div className="flex items-center gap-4">
                  <div className="w-14 h-14 rounded-2xl bg-emerald-500 flex items-center justify-center text-2xl font-black">
                    {patientProfile.name.slice(0, 1)}
                  </div>
                  <div>
                    <div className="flex items-center gap-2">
                      <h2 className="text-2xl font-extrabold">{patientProfile.name} 님</h2>
                      <span className="text-sm text-slate-300">({patientProfile.age}세)</span>
                      <span className="px-2.5 py-0.5 rounded-full text-xs font-bold bg-emerald-500/20 text-emerald-300 border border-emerald-400/30">
                        실시간 연결됨
                      </span>
                    </div>
                    <div className="flex flex-wrap gap-1.5 mt-2">
                      {patientProfile.conditions.map((c) => (
                        <span key={c} className="px-2.5 py-0.5 rounded-lg bg-white/10 text-xs font-bold text-teal-200">
                          #{c}
                        </span>
                      ))}
                    </div>
                  </div>
                </div>
                <div className="text-right">
                  <div className="text-xs text-slate-400">연결 코드</div>
                  <div className="font-mono text-lg font-extrabold tracking-widest text-emerald-400">
                    {linkedPatientCode}
                  </div>
                </div>
              </div>

              {/* 보호자용 핵심 건강 수치 요약 카드 그리드 */}
              <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
                {/* 오늘 활동량(걸음 수 / 만보) 카드 (보호자 대시보드 기본 표시) */}
                {(() => {
                  const guardianSteps = todayMetrics.steps ?? 0;
                  const guardianDistance = ((guardianSteps * 0.7) / 1000).toFixed(2);
                  const guardianActivity = evaluateActivity(guardianSteps, dailyStepGoal);

                  return (
                    <div className="bg-white rounded-3xl p-5 border border-emerald-200/80 shadow-sm">
                      <div className="flex items-center justify-between mb-3 gap-1">
                        <span className="text-sm font-bold text-slate-500 flex items-center gap-1.5">
                          <Footprints className="w-4 h-4 text-emerald-600" /> 오늘 활동량
                        </span>
                        <span className={`px-2.5 py-0.5 rounded-full text-xs font-extrabold border ${guardianActivity.color}`}>
                          {guardianActivity.label}
                        </span>
                      </div>
                      <div className="text-2xl sm:text-3xl font-black text-slate-900">
                        {guardianSteps.toLocaleString()}
                        <span className="text-xs font-semibold text-slate-500 ml-1">보</span>
                      </div>
                      <div className="flex items-center justify-between text-xs sm:text-sm text-slate-600 mt-2 font-medium">
                        <span className="font-extrabold text-emerald-700">{formatManBo(guardianSteps)}</span>
                        <span>이동 거리 약 <strong>{guardianDistance}km</strong></span>
                      </div>
                    </div>
                  );
                })()}

                {/* 혈압 카드 */}
                {showBPModule && (
                  <div className="bg-white rounded-3xl p-5 border border-slate-200 shadow-sm">
                    <div className="flex items-center justify-between mb-3">
                      <span className="text-sm font-bold text-slate-500 flex items-center gap-1.5">
                        <Heart className="w-4 h-4 text-rose-500" /> 최근 혈압 / 맥박
                      </span>
                      <span className={`px-2.5 py-0.5 rounded-full text-xs font-extrabold border ${evaluateBP(todayMetrics.sys, todayMetrics.dia).color}`}>
                        {evaluateBP(todayMetrics.sys, todayMetrics.dia).label}
                      </span>
                    </div>
                    <div className="text-3xl font-black text-slate-900">
                      {todayMetrics.sys}
                      <span className="text-xl font-bold text-slate-400">/{todayMetrics.dia}</span>
                      <span className="text-xs font-semibold text-slate-500 ml-1">mmHg</span>
                    </div>
                    <div className="text-sm text-slate-600 mt-2 font-medium">
                      맥박: <strong>{todayMetrics.pulse}</strong> 회/분
                    </div>
                  </div>
                )}

                {/* 간 수치 카드 */}
                {showLiverModule && (
                  <div className="bg-white rounded-3xl p-5 border border-slate-200 shadow-sm">
                    <div className="flex items-center justify-between mb-3">
                      <span className="text-sm font-bold text-slate-500 flex items-center gap-1.5">
                        <ShieldCheck className="w-4 h-4 text-amber-600" /> 간 기능 (AST/ALT)
                      </span>
                      <span className={`px-2.5 py-0.5 rounded-full text-xs font-extrabold border ${evaluateLiver(todayMetrics.ast, todayMetrics.alt, liverForm.jaundice).color}`}>
                        {evaluateLiver(todayMetrics.ast, todayMetrics.alt, liverForm.jaundice).label}
                      </span>
                    </div>
                    <div className="text-3xl font-black text-slate-900">
                      {todayMetrics.ast}
                      <span className="text-xl font-bold text-slate-400"> / {todayMetrics.alt}</span>
                      <span className="text-xs font-semibold text-slate-500 ml-1">IU/L</span>
                    </div>
                    <div className="text-sm text-slate-600 mt-2 font-medium">
                      컨디션 피로도: <strong>{todayMetrics.fatigue}</strong>
                    </div>
                  </div>
                )}

                {/* 치매 인지 및 안전 카드 */}
                {showDementiaModule && (
                  <div className="bg-white rounded-3xl p-5 border border-slate-200 shadow-sm">
                    <div className="flex items-center justify-between mb-3">
                      <span className="text-sm font-bold text-slate-500 flex items-center gap-1.5">
                        <Brain className="w-4 h-4 text-purple-600" /> 치매 인지 / 안전
                      </span>
                      <span className={`px-2.5 py-0.5 rounded-full text-xs font-extrabold border ${dementiaCheck.quizSolved ? 'text-emerald-600 bg-emerald-50 border-emerald-200' : 'text-rose-600 bg-rose-50 border-rose-200'}`}>
                        {dementiaCheck.quizSolved ? '인지 정상' : '퀴즈 오답'}
                      </span>
                    </div>
                    <div className="text-base font-extrabold text-slate-900 mt-1">
                      {dementiaCheck.safetyStatus}
                    </div>
                    <div className="text-xs text-slate-600 mt-2.5 space-y-1 font-medium">
                      <div>• 아침 복약: {dementiaCheck.medMorning ? '✅ 완료' : '❌ 미완료'}</div>
                      <div>• 저녁 복약: {dementiaCheck.medEvening ? '✅ 완료' : '⏳ 예정'}</div>
                    </div>
                  </div>
                )}

                {/* 혈당 카드 */}
                {showGlucoseModule && (
                  <div className="bg-white rounded-3xl p-5 border border-slate-200 shadow-sm">
                    <div className="flex items-center justify-between mb-3">
                      <span className="text-sm font-bold text-slate-500 flex items-center gap-1.5">
                        <Droplet className="w-4 h-4 text-blue-600" /> 최근 혈당 ({glucoseForm.type})
                      </span>
                      <span className={`px-2.5 py-0.5 rounded-full text-xs font-extrabold border ${evaluateGlucose(todayMetrics.glucose, glucoseForm.type).color}`}>
                        {evaluateGlucose(todayMetrics.glucose, glucoseForm.type).label}
                      </span>
                    </div>
                    <div className="text-3xl font-black text-slate-900">
                      {todayMetrics.glucose}
                      <span className="text-xs font-semibold text-slate-500 ml-1">mg/dL</span>
                    </div>
                    <div className="text-sm text-slate-600 mt-2 font-medium">
                      목표 범위: 70 ~ 130 mg/dL
                    </div>
                  </div>
                )}

                {/* 천식 카드 */}
                {showAsthmaModule && (
                  <div className="bg-white rounded-3xl p-5 border border-slate-200 shadow-sm">
                    <div className="flex items-center justify-between mb-3">
                      <span className="text-sm font-bold text-slate-500 flex items-center gap-1.5">
                        <Wind className="w-4 h-4 text-teal-600" /> 호흡 상태 (PEF)
                      </span>
                      <span className={`px-2.5 py-0.5 rounded-full text-xs font-extrabold border ${evaluateAsthma(todayMetrics.pef, asthmaForm.comfort).color}`}>
                        {evaluateAsthma(todayMetrics.pef, asthmaForm.comfort).label}
                      </span>
                    </div>
                    <div className="text-3xl font-black text-slate-900">
                      {todayMetrics.pef}
                      <span className="text-xs font-semibold text-slate-500 ml-1">L/min</span>
                    </div>
                    <div className="text-sm text-slate-600 mt-2 font-medium">
                      호흡 느낌: <strong>{asthmaForm.comfort}</strong>
                    </div>
                  </div>
                )}
              </div>

              {/* 보호자용: 환자 실시간 위치 지도 & 오늘의 복약 이행 현황 */}
              <div className="grid grid-cols-1 lg:grid-cols-12 gap-6">
                <div className="lg:col-span-5">
                  <LiveLocationCard
                    patientName={patientProfile.name}
                    location={patientLocation}
                    onRefresh={handleRefreshLocation}
                    isGuardianView={true}
                  />
                </div>

                <div className="lg:col-span-7 bg-white rounded-3xl p-6 border border-slate-200 shadow-sm flex flex-col justify-between">
                  <div>
                    <div className="flex items-center justify-between mb-4">
                      <div>
                        <h3 className="text-lg font-extrabold text-slate-900 flex items-center gap-2">
                          <Pill className="w-5 h-5 text-emerald-600" />
                          {patientProfile.name}님 오늘의 AI 복약 알람 이행 현황
                        </h3>
                        <p className="text-xs text-slate-500 mt-0.5">
                          환자 기기에서 설정한 약 복용 시간과 복용 완료 여부가 실시간으로 표시됩니다.
                        </p>
                      </div>
                      <span className="px-3 py-1 rounded-full text-xs font-extrabold bg-emerald-50 text-emerald-700 border border-emerald-200">
                        완료 {medAlarms.filter((a) => a.takenToday).length} / {medAlarms.length}건
                      </span>
                    </div>

                    <div className="space-y-2.5">
                      {medAlarms.map((alarm) => (
                        <div
                          key={alarm.id}
                          className="p-3.5 rounded-2xl bg-slate-50 border border-slate-200/80 flex items-center justify-between gap-3"
                        >
                          <div>
                            <div className="flex items-center gap-2">
                              <span className="font-mono text-sm font-extrabold text-teal-700">{alarm.time}</span>
                              <span className="font-bold text-slate-900 text-sm">{alarm.medName}</span>
                            </div>
                            <div className="text-xs text-slate-500 mt-0.5">멘트: “{alarm.voiceMessage}”</div>
                          </div>
                          <span
                            className={`px-3 py-1 rounded-full text-xs font-extrabold shrink-0 ${
                              alarm.takenToday
                                ? 'bg-emerald-100 text-emerald-800'
                                : 'bg-amber-100 text-amber-800'
                            }`}
                          >
                            {alarm.takenToday ? '✅ 복용 완료' : '⏳ 복용 대기중'}
                          </span>
                        </div>
                      ))}
                    </div>
                  </div>
                </div>
              </div>

              {/* 최근 7일 건강 추이 차트 (보호자도 동일하게 열람) */}
              <HealthTrendChartSection
                healthHistory={healthHistory}
                activeChartMetric={activeChartMetric}
                setActiveChartMetric={setActiveChartMetric}
              />
            </div>
          )}
        </main>
      )}
    </div>
  );
}

// -----------------------------------------------------------------------------
// 최근 7일 수치 변화 시각화 차트 컴포넌트
// -----------------------------------------------------------------------------
function HealthTrendChartSection({ healthHistory, activeChartMetric, setActiveChartMetric }) {
  const chartTabs = [
    { id: 'bp', label: '혈압 추이 (수축기/이완기)' },
    { id: 'liver', label: '간 수치 (AST/ALT)' },
    { id: 'glucose', label: '혈당 변화 (mg/dL)' },
    { id: 'asthma', label: '천식 호기유속 (PEF)' },
    { id: 'steps', label: '활동량 (걸음 수)' },
  ];

  return (
    <section className="bg-white rounded-3xl p-6 sm:p-7 border border-slate-200/80 shadow-sm">
      <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-6">
        <div>
          <h2 className="text-xl font-extrabold text-slate-900 flex items-center gap-2">
            <TrendingUp className="w-6 h-6 text-emerald-600" />
            최근 7일 건강 수치 변화 그래프
          </h2>
          <p className="text-sm text-slate-500 mt-0.5">
            날짜별 수치 흐름을 확인하여 급격한 건강 변화를 조기에 파악할 수 있습니다.
          </p>
        </div>

        {/* 차트 지표 선택 탭 버튼 */}
        <div className="flex flex-wrap gap-1.5 bg-slate-100 p-1.5 rounded-2xl">
          {chartTabs.map((tab) => (
            <button
              key={tab.id}
              type="button"
              onClick={() => setActiveChartMetric(tab.id)}
              className={`px-3 py-1.5 rounded-xl text-xs sm:text-sm font-bold transition-all ${
                activeChartMetric === tab.id
                  ? 'bg-white text-emerald-700 shadow-xs'
                  : 'text-slate-600 hover:text-slate-900'
              }`}
            >
              {tab.label}
            </button>
          ))}
        </div>
      </div>

      {/* 반응형 Recharts 선 그래프 / 활동량 막대 그래프 */}
      <div className="w-full h-72 sm:h-80">
        <ResponsiveContainer width="100%" height="100%">
          {activeChartMetric === 'steps' ? (
            <BarChart data={healthHistory} margin={{ top: 10, right: 20, left: 0, bottom: 5 }}>
              <CartesianGrid strokeDasharray="3 3" stroke="#e2e8f0" />
              <XAxis dataKey="date" tick={{ fontSize: 13, fontWeight: 600, fill: '#475569' }} />
              <YAxis tick={{ fontSize: 12, fill: '#64748b' }} />
              <Tooltip
                formatter={(value) => [`${Number(value).toLocaleString()}보 (${(Number(value) / 10000).toFixed(2)}만 보)`, '걸음 수']}
                contentStyle={{
                  borderRadius: '16px',
                  border: '1px solid #cbd5e1',
                  boxShadow: '0 10px 15px -3px rgba(0,0,0,0.1)',
                  fontWeight: 700,
                }}
              />
              <ReferenceLine y={10000} stroke="#059669" strokeDasharray="4 4" label={{ value: '일일 목표(1만보)', fill: '#047857', fontSize: 11 }} />
              <Bar dataKey="steps" name="걸음 수 (보)" fill="#10b981" radius={[10, 10, 0, 0]} maxBarSize={44} />
            </BarChart>
          ) : (
            <LineChart data={healthHistory} margin={{ top: 10, right: 20, left: 0, bottom: 5 }}>
              <CartesianGrid strokeDasharray="3 3" stroke="#e2e8f0" />
              <XAxis dataKey="date" tick={{ fontSize: 13, fontWeight: 600, fill: '#475569' }} />
              <YAxis tick={{ fontSize: 12, fill: '#64748b' }} />
              <Tooltip
                contentStyle={{
                  borderRadius: '16px',
                  border: '1px solid #cbd5e1',
                  boxShadow: '0 10px 15px -3px rgba(0,0,0,0.1)',
                  fontWeight: 700,
                }}
              />

              {activeChartMetric === 'bp' && (
                <>
                  <ReferenceLine y={140} stroke="#f43f5e" strokeDasharray="4 4" label={{ value: '고혈압 주의선(140)', fill: '#e11d48', fontSize: 11 }} />
                  <Line
                    type="monotone"
                    dataKey="sys"
                    name="수축기 혈압 (mmHg)"
                    stroke="#e11d48"
                    strokeWidth={3}
                    dot={{ r: 5, fill: '#e11d48' }}
                    activeDot={{ r: 7 }}
                  />
                  <Line
                    type="monotone"
                    dataKey="dia"
                    name="이완기 혈압 (mmHg)"
                    stroke="#0d9488"
                    strokeWidth={3}
                    dot={{ r: 5, fill: '#0d9488' }}
                  />
                </>
              )}

              {activeChartMetric === 'liver' && (
                <>
                  <ReferenceLine y={40} stroke="#f59e0b" strokeDasharray="4 4" label={{ value: '정상 상한선(40)', fill: '#d97706', fontSize: 11 }} />
                  <Line
                    type="monotone"
                    dataKey="ast"
                    name="AST (IU/L)"
                    stroke="#d97706"
                    strokeWidth={3}
                    dot={{ r: 5, fill: '#d97706' }}
                  />
                  <Line
                    type="monotone"
                    dataKey="alt"
                    name="ALT (IU/L)"
                    stroke="#059669"
                    strokeWidth={3}
                    dot={{ r: 5, fill: '#059669' }}
                  />
                </>
              )}

              {activeChartMetric === 'glucose' && (
                <>
                  <ReferenceLine y={126} stroke="#ef4444" strokeDasharray="4 4" label={{ value: '공복 주의선(126)', fill: '#dc2626', fontSize: 11 }} />
                  <Line
                    type="monotone"
                    dataKey="glucose"
                    name="혈당 (mg/dL)"
                    stroke="#2563eb"
                    strokeWidth={3}
                    dot={{ r: 5, fill: '#2563eb' }}
                  />
                </>
              )}

              {activeChartMetric === 'asthma' && (
                <>
                  <ReferenceLine y={350} stroke="#0d9488" strokeDasharray="4 4" label={{ value: '권장 기준선(350)', fill: '#0f766e', fontSize: 11 }} />
                  <Line
                    type="monotone"
                    dataKey="pef"
                    name="최대호기유속 PEF (L/min)"
                    stroke="#0d9488"
                    strokeWidth={3}
                    dot={{ r: 5, fill: '#0d9488' }}
                  />
                </>
              )}
            </LineChart>
          )}
        </ResponsiveContainer>
      </div>
    </section>
  );
}

// -----------------------------------------------------------------------------
// 신규 컴포넌트 1: 실시간 환자 위치 확인 카드 (환자/보호자 공용)
// -----------------------------------------------------------------------------
function LiveLocationCard({ patientName, location, onRefresh, isGuardianView }) {
  return (
    <div className="bg-white rounded-3xl p-6 border border-slate-200/80 shadow-sm h-full flex flex-col justify-between space-y-4">
      <div>
        <div className="flex items-center justify-between gap-2 mb-3">
          <div className="flex items-center gap-2">
            <div className="p-2.5 rounded-xl bg-sky-100 text-sky-600">
              <MapPin className="w-5 h-5" />
            </div>
            <div>
              <h3 className="text-lg font-extrabold text-slate-900">
                {isGuardianView ? `${patientName}님 실시간 현재 위치` : '내 실시간 위치 공유'}
              </h3>
              <p className="text-xs text-slate-500">마지막 갱신: {location.updatedAt}</p>
            </div>
          </div>
          <span className="px-2.5 py-1 rounded-full text-xs font-extrabold bg-emerald-50 text-emerald-700 border border-emerald-200 flex items-center gap-1">
            <span className="w-2 h-2 rounded-full bg-emerald-500 animate-ping" />
            공유 중
          </span>
        </div>

        {/* 인터랙티브 시각 지도 레이더 UI */}
        <div className="relative h-44 rounded-2xl bg-gradient-to-br from-sky-50 via-teal-50 to-emerald-50 border border-sky-200/80 overflow-hidden flex items-center justify-center">
          {/* 지도 격자 및 도로 라인 표현 */}
          <div
            className="absolute inset-0 opacity-35"
            style={{
              backgroundImage:
                'linear-gradient(to right, #94a3b8 1px, transparent 1px), linear-gradient(to bottom, #94a3b8 1px, transparent 1px)',
              backgroundSize: '28px 28px',
            }}
          />
          <div className="absolute w-36 h-36 rounded-full bg-emerald-400/15 border border-emerald-400/40 animate-pulse" />
          <div className="absolute w-20 h-20 rounded-full bg-sky-400/20 border border-sky-400/50" />

          {/* 환자 현재 위치 핀 */}
          <div className="relative z-10 flex flex-col items-center">
            <div className="px-3 py-1 rounded-full bg-slate-900 text-white text-xs font-extrabold shadow-md mb-1.5 flex items-center gap-1">
              <Navigation className="w-3 h-3 text-emerald-400" />
              {patientName}님 현재 위치
            </div>
            <div className="w-9 h-9 rounded-full bg-rose-600 text-white flex items-center justify-center shadow-lg ring-4 ring-white">
              <MapPin className="w-5 h-5" />
            </div>
          </div>

          <span className="absolute bottom-2 right-2.5 px-2 py-0.5 rounded-md bg-white/90 text-[11px] font-mono font-bold text-slate-600 border border-slate-200">
            {location.lat}, {location.lng}
          </span>
        </div>

        {/* 상세 주소 및 상태 요약 */}
        <div className="mt-3 p-3.5 rounded-2xl bg-slate-50 border border-slate-200/70 space-y-1">
          <div className="text-sm font-extrabold text-slate-900">{location.address}</div>
          <div className="text-xs font-bold text-emerald-700 flex items-center gap-1">
            <ShieldCheck className="w-3.5 h-3.5" />
            {location.statusText} ({location.source})
          </div>
        </div>
      </div>

      <button
        type="button"
        onClick={onRefresh}
        disabled={location.isLoading}
        className="w-full py-3 rounded-xl bg-sky-600 hover:bg-sky-700 disabled:opacity-60 text-white font-bold text-sm flex items-center justify-center gap-2 transition-colors"
      >
        <RefreshCw className={`w-4 h-4 ${location.isLoading ? 'animate-spin' : ''}`} />
        {location.isLoading ? '현재 위치 확인 중...' : '현재 위치 새로고침 및 전송'}
      </button>
    </div>
  );
}

// -----------------------------------------------------------------------------
// 신규 컴포넌트 2: 긴급 119/112 신고 및 가족 원터치 전화 바
// -----------------------------------------------------------------------------
function EmergencyAndFamilyCallSection({
  familyContacts,
  showAddContactForm,
  setShowAddContactForm,
  newContactForm,
  setNewContactForm,
  handleAddFamilyContact,
  onDeleteContact,
  onEmergencyClick,
  onFamilyCallClick,
}) {
  const relationPresets = ['엄마', '아빠', '오빠', '언니', '할머니', '할아버지', '보호자', '기타 직접 입력'];

  return (
    <section className="bg-white rounded-3xl p-5 sm:p-6 border-2 border-rose-100 shadow-sm space-y-4">
      <div className="flex flex-col lg:flex-row lg:items-center justify-between gap-4">
        {/* 왼쪽: 119 / 112 즉시 긴급 호출 버튼 */}
        <div className="flex flex-wrap items-center gap-3">
          <div className="flex items-center gap-2 mr-1">
            <div className="w-10 h-10 rounded-xl bg-rose-100 text-rose-600 flex items-center justify-center">
              <Siren className="w-6 h-6" />
            </div>
            <div>
              <h2 className="text-base sm:text-lg font-black text-slate-900">긴급 SOS & 가족 바로 전화</h2>
              <p className="text-xs text-slate-500">위급 시 버튼 하나로 즉시 연결됩니다</p>
            </div>
          </div>

          <button
            type="button"
            onClick={() => onEmergencyClick('119', '화재·구조·구급 응급신고')}
            className="px-4 py-3 rounded-2xl bg-rose-600 hover:bg-rose-700 text-white font-black text-sm sm:text-base shadow-sm flex items-center gap-2 transition-transform active:scale-95"
          >
            <PhoneCall className="w-4 h-4" />
            119 응급신고
          </button>

          <button
            type="button"
            onClick={() => onEmergencyClick('112', '경찰 범죄·실종 긴급신고')}
            className="px-4 py-3 rounded-2xl bg-indigo-700 hover:bg-indigo-800 text-white font-black text-sm sm:text-base shadow-sm flex items-center gap-2 transition-transform active:scale-95"
          >
            <ShieldCheck className="w-4 h-4" />
            112 경찰신고
          </button>
        </div>

        {/* 오른쪽: 가족 연락처 추가 버튼 */}
        <button
          type="button"
          onClick={() => setShowAddContactForm((prev) => !prev)}
          className="px-4 py-2.5 rounded-xl bg-emerald-50 hover:bg-emerald-100 text-emerald-800 border border-emerald-200 font-extrabold text-sm flex items-center justify-center gap-1.5 self-start lg:self-auto"
        >
          <Plus className="w-4 h-4" />
          가족/보호자 전화 추가
        </button>
      </div>

      {/* 가족 연락처 추가 입력 폼 */}
      {showAddContactForm && (
        <form
          onSubmit={handleAddFamilyContact}
          className="p-4 rounded-2xl bg-slate-50 border border-slate-200 grid grid-cols-1 sm:grid-cols-4 gap-3 items-end"
        >
          <div>
            <label className="block text-xs font-extrabold text-slate-600 mb-1">호칭 (관계)</label>
            <select
              value={newContactForm.relation}
              onChange={(e) => setNewContactForm({ ...newContactForm, relation: e.target.value })}
              className="w-full px-3 py-2.5 rounded-xl border border-slate-300 bg-white text-sm font-bold"
            >
              {relationPresets.map((rel) => (
                <option key={rel} value={rel}>
                  {rel}
                </option>
              ))}
            </select>
            {newContactForm.relation === '기타 직접 입력' && (
              <input
                type="text"
                value={newContactForm.customRelation}
                onChange={(e) => setNewContactForm({ ...newContactForm, customRelation: e.target.value })}
                placeholder="예: 이모, 주치의"
                className="mt-2 w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-sm font-bold"
              />
            )}
          </div>

          <div>
            <label className="block text-xs font-extrabold text-slate-600 mb-1">성함</label>
            <input
              type="text"
              value={newContactForm.name}
              onChange={(e) => setNewContactForm({ ...newContactForm, name: e.target.value })}
              placeholder="예: 김민준"
              className="w-full px-3 py-2.5 rounded-xl border border-slate-300 bg-white text-sm font-bold"
            />
          </div>

          <div>
            <label className="block text-xs font-extrabold text-slate-600 mb-1">전화번호</label>
            <input
              type="tel"
              value={newContactForm.phone}
              onChange={(e) => setNewContactForm({ ...newContactForm, phone: e.target.value })}
              placeholder="예: 010-1234-5678"
              className="w-full px-3 py-2.5 rounded-xl border border-slate-300 bg-white text-sm font-bold"
            />
          </div>

          <div className="flex gap-2">
            <button
              type="submit"
              className="flex-1 py-2.5 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold text-sm"
            >
              저장
            </button>
            <button
              type="button"
              onClick={() => setShowAddContactForm(false)}
              className="py-2.5 px-3 rounded-xl bg-white border border-slate-300 text-slate-600 font-bold text-sm"
            >
              취소
            </button>
          </div>
        </form>
      )}

      {/* 등록된 가족 원터치 전화 버튼 목록 (엄마, 아빠, 오빠, 할머니, 할아버지 등) */}
      <div className="flex flex-wrap items-center gap-2.5 pt-1">
        {familyContacts.map((contact) => (
          <div
            key={contact.id}
            className="group inline-flex items-center bg-slate-50 hover:bg-emerald-50 border border-slate-200 hover:border-emerald-300 rounded-2xl p-1.5 pr-2.5 transition-all"
          >
            <button
              type="button"
              onClick={() => onFamilyCallClick(contact)}
              className="flex items-center gap-2.5 px-2.5 py-1.5 text-left"
            >
              <span className="w-8 h-8 rounded-xl bg-emerald-600 text-white flex items-center justify-center shrink-0">
                <Phone className="w-4 h-4" />
              </span>
              <div>
                <div className="text-sm font-extrabold text-slate-900 leading-tight">
                  {contact.relation} <span className="text-slate-500 font-semibold">({contact.name})</span>
                </div>
                <div className="text-xs font-mono text-emerald-700 font-bold">{contact.phone}</div>
              </div>
            </button>
            <button
              type="button"
              onClick={() => onDeleteContact(contact.id)}
              className="ml-1 p-1 rounded-lg text-slate-300 hover:text-rose-600 hover:bg-rose-50 opacity-70 group-hover:opacity-100"
              title="연락처 삭제"
            >
              <X className="w-3.5 h-3.5" />
            </button>
          </div>
        ))}
      </div>
    </section>
  );
}