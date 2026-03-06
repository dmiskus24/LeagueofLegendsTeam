# LeagueofLegendsTeam
import React, { useEffect, useMemo, useState } from "react";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Textarea } from "@/components/ui/textarea";
import { Badge } from "@/components/ui/badge";
import { Tabs, TabsContent, TabsList, TabsTrigger } from "@/components/ui/tabs";
import { Alert, AlertDescription } from "@/components/ui/alert";
import { ScrollArea } from "@/components/ui/scroll-area";
import { Separator } from "@/components/ui/separator";
import { Download, Upload, Wand2, ShieldBan, Trophy, Users, Swords, RefreshCcw } from "lucide-react";

/**
 * LoL Draft Optimizer
 *
 * What this app does:
 * - Lets you enter 5 players and each player's champion pool.
 * - Lets you enter banned champions.
 * - Scores all valid assignments and returns the best team comps.
 * - Supports importing your own champion metadata + synergy dataset.
 *
 * Recommended data contract for custom import:
 * {
 *   "champions": {
 *     "Ahri": { "roles": ["MID"], "tags": ["poke", "pick", "magic"] },
 *     "Sejuani": { "roles": ["JGL"], "tags": ["engage", "tank", "frontline"] }
 *   },
 *   "synergy": {
 *     "Ahri|Sejuani": 7.2,
 *     "Xayah|Rakan": 12.0
 *   },
 *   "antiBanPriority": {
 *     "Ahri": 6,
 *     "Sejuani": 4
 *   }
 * }
 *
 * Synergy score meaning:
 * positive = stronger together
 * negative = weaker together
 */

const DEFAULT_PLAYERS = [
  { id: 1, role: "TOP", name: "Top", pool: "Ornn, Renekton, Aatrox, Gnar" },
  { id: 2, role: "JGL", name: "Jungle", pool: "Sejuani, Jarvan IV, Vi, Maokai" },
  { id: 3, role: "MID", name: "Mid", pool: "Ahri, Orianna, Taliyah, Sylas" },
  { id: 4, role: "ADC", name: "ADC", pool: "Jinx, Xayah, Ashe, Kai'Sa" },
  { id: 5, role: "SUP", name: "Support", pool: "Rakan, Nautilus, Thresh, Lulu" },
];

const SAMPLE_DATA = {
  champions: {
    "Ornn": { roles: ["TOP"], tags: ["tank", "engage", "frontline"] },
    "Renekton": { roles: ["TOP"], tags: ["lane", "ad", "dive"] },
    "Aatrox": { roles: ["TOP"], tags: ["ad", "drain", "skirmish"] },
    "Gnar": { roles: ["TOP"], tags: ["engage", "teamfight", "range"] },
    "Sejuani": { roles: ["JGL"], tags: ["tank", "engage", "frontline"] },
    "Jarvan IV": { roles: ["JGL"], tags: ["engage", "dive", "ad"] },
    "Vi": { roles: ["JGL"], tags: ["pick", "dive", "ad"] },
    "Maokai": { roles: ["JGL", "SUP"], tags: ["engage", "tank", "vision"] },
    "Ahri": { roles: ["MID"], tags: ["pick", "magic", "mobility"] },
    "Orianna": { roles: ["MID"], tags: ["magic", "teamfight", "control"] },
    "Taliyah": { roles: ["MID", "JGL"], tags: ["pick", "roam", "magic"] },
    "Sylas": { roles: ["MID"], tags: ["skirmish", "magic", "dive"] },
    "Jinx": { roles: ["ADC"], tags: ["hypercarry", "range", "teamfight"] },
    "Xayah": { roles: ["ADC"], tags: ["selfpeel", "teamfight", "ad"] },
    "Ashe": { roles: ["ADC", "SUP"], tags: ["utility", "pick", "range"] },
    "Kai'Sa": { roles: ["ADC"], tags: ["dive", "burst", "hybrid"] },
    "Rakan": { roles: ["SUP"], tags: ["engage", "mobility", "peel"] },
    "Nautilus": { roles: ["SUP"], tags: ["engage", "tank", "pick"] },
    "Thresh": { roles: ["SUP"], tags: ["pick", "peel", "playmaking"] },
    "Lulu": { roles: ["SUP"], tags: ["enchanter", "protect", "scaling"] },
  },
  synergy: {
    "Ornn|Sejuani": 6,
    "Ornn|Orianna": 4,
    "Ornn|Jinx": 5,
    "Renekton|Jarvan IV": 5,
    "Renekton|Taliyah": 5,
    "Aatrox|Orianna": 3,
    "Gnar|Sejuani": 5,
    "Gnar|Ahri": 3,

    "Sejuani|Ahri": 5,
    "Sejuani|Orianna": 7,
    "Sejuani|Jinx": 4,
    "Jarvan IV|Orianna": 12,
    "Jarvan IV|Kai'Sa": 8,
    "Jarvan IV|Rakan": 6,
    "Vi|Ahri": 8,
    "Vi|Kai'Sa": 8,
    "Maokai|Jinx": 5,
    "Maokai|Orianna": 6,

    "Ahri|Ashe": 4,
    "Ahri|Nautilus": 5,
    "Orianna|Rakan": 8,
    "Orianna|Nautilus": 5,
    "Taliyah|Nautilus": 6,
    "Sylas|Rakan": 4,

    "Jinx|Lulu": 11,
    "Jinx|Thresh": 7,
    "Xayah|Rakan": 14,
    "Ashe|Nautilus": 8,
    "Kai'Sa|Rakan": 8,
    "Kai'Sa|Nautilus": 6,

    "Renekton|Lulu": -2,
    "Aatrox|Lulu": -1,
    "Jinx|Jarvan IV": -1,
    "Xayah|Lulu": 2,
    "Ashe|Thresh": 6,
    "Ornn|Lulu": 2,
  },
  antiBanPriority: {
    "Xayah": 5,
    "Rakan": 6,
    "Jarvan IV": 4,
    "Orianna": 4,
    "Jinx": 5,
    "Lulu": 4,
    "Kai'Sa": 3,
    "Nautilus": 3,
  },
};

const ROLE_ORDER = ["TOP", "JGL", "MID", "ADC", "SUP"];
const TAG_BONUSES = {
  frontToBack: 3,
  engageDensity: 2,
  magicPhysicalMix: 2,
  protectCarry: 3,
  pickComp: 2,
};

function normChampionName(value) {
  return value
    .trim()
    .replace(/\s+/g, " ")
    .replace(/’/g, "'");
}

function pairKey(a, b) {
  return [a, b].sort((x, y) => x.localeCompare(y)).join("|");
}

function parsePool(poolText) {
  return poolText
    .split(",")
    .map((x) => normChampionName(x))
    .filter(Boolean);
}

function tagSet(comp, championData) {
  const tags = new Set();
  comp.forEach((pick) => {
    const champ = championData[pick.champion];
    (champ?.tags || []).forEach((t) => tags.add(t));
  });
  return tags;
}

function countTag(comp, championData, tag) {
  return comp.filter((pick) => championData[pick.champion]?.tags?.includes(tag)).length;
}

function uniqueChampionsInPlayers(players) {
  return Array.from(
    new Set(players.flatMap((p) => parsePool(p.pool)))
  ).sort((a, b) => a.localeCompare(b));
}

function evaluateComp(comp, data, bannedSet) {
  const championData = data.champions || {};
  const synergy = data.synergy || {};
  let score = 0;
  let details = [];

  for (let i = 0; i < comp.length; i++) {
    for (let j = i + 1; j < comp.length; j++) {
      const a = comp[i].champion;
      const b = comp[j].champion;
      const s = Number(synergy[pairKey(a, b)] || 0);
      score += s;
      if (s !== 0) details.push(`${a} + ${b}: ${s > 0 ? "+" : ""}${s.toFixed(1)}`);
    }
  }

  const tags = tagSet(comp, championData);
  const frontlineCount = countTag(comp, championData, "frontline") + countTag(comp, championData, "tank");
  const engageCount = countTag(comp, championData, "engage");
  const protectCount = countTag(comp, championData, "protect") + countTag(comp, championData, "peel");
  const carryCount = countTag(comp, championData, "hypercarry") + countTag(comp, championData, "range");
  const pickCount = countTag(comp, championData, "pick");
  const magicCount = countTag(comp, championData, "magic");
  const adCount = countTag(comp, championData, "ad");

  if (frontlineCount >= 2 && (tags.has("hypercarry") || tags.has("teamfight"))) {
    score += TAG_BONUSES.frontToBack;
    details.push(`Front-to-back structure: +${TAG_BONUSES.frontToBack}`);
  }
  if (engageCount >= 2) {
    score += TAG_BONUSES.engageDensity;
    details.push(`Reliable engage density: +${TAG_BONUSES.engageDensity}`);
  }
  if (magicCount >= 1 && adCount >= 1) {
    score += TAG_BONUSES.magicPhysicalMix;
    details.push(`Mixed damage profile: +${TAG_BONUSES.magicPhysicalMix}`);
  }
  if (protectCount >= 1 && carryCount >= 1) {
    score += TAG_BONUSES.protectCarry;
    details.push(`Carry protection tools: +${TAG_BONUSES.protectCarry}`);
  }
  if (pickCount >= 2) {
    score += TAG_BONUSES.pickComp;
    details.push(`Pick potential layering: +${TAG_BONUSES.pickComp}`);
  }

  const exposedPriority = comp.reduce((sum, pick) => {
    const v = Number(data.antiBanPriority?.[pick.champion] || 0);
    return sum + v;
  }, 0);

  const banRelief = Array.from(bannedSet).reduce((sum, ban) => sum + Number(data.antiBanPriority?.[ban] || 0), 0) * 0.15;
  score += banRelief;
  if (banRelief > 0) details.push(`Enemy bans removed premium meta options: +${banRelief.toFixed(1)}`);

  return {
    score: Number((score - exposedPriority * 0.05).toFixed(2)),
    details,
    exposedPriority,
  };
}

function generateBestComps(players, bans, data, topN = 10) {
  const bannedSet = new Set(
    bans
      .split(",")
      .map((b) => normChampionName(b))
      .filter(Boolean)
  );

  const pools = players.map((p) => ({
    ...p,
    parsedPool: parsePool(p.pool).filter((champ) => !bannedSet.has(champ)),
  }));

  if (pools.some((p) => p.parsedPool.length === 0)) {
    return {
      error: "At least one player has no available champions after bans.",
      results: [],
      bannedSet,
      pools,
    };
  }

  const results = [];
  const used = new Set();

  function dfs(idx, current) {
    if (idx === pools.length) {
      const scored = evaluateComp(current, data, bannedSet);
      results.push({
        comp: [...current],
        ...scored,
      });
      return;
    }

    const player = pools[idx];
    for (const champ of player.parsedPool) {
      if (used.has(champ)) continue;
      used.add(champ);
      current.push({
        playerId: player.id,
        playerName: player.name,
        role: player.role,
        champion: champ,
      });
      dfs(idx + 1, current);
      current.pop();
      used.delete(champ);
    }
  }

  dfs(0, []);

  results.sort((a, b) => b.score - a.score);

  return {
    error: results.length ? null : "No valid unique-champion compositions found.",
    results: results.slice(0, topN),
    bannedSet,
    pools,
    totalEnumerated: results.length,
  };
}

function championRoleFit(champName, role, data) {
  const roles = data.champions?.[champName]?.roles || [];
  return roles.includes(role);
}

function validatePlayers(players, data) {
  const warnings = [];

  players.forEach((p) => {
    const champs = parsePool(p.pool);
    champs.forEach((champ) => {
      if (!data.champions?.[champ]) {
        warnings.push(`${p.name || p.role}: ${champ} is not in the loaded dataset.`);
      } else if (!championRoleFit(champ, p.role, data)) {
        warnings.push(`${p.name || p.role}: ${champ} is not tagged for ${p.role} in the loaded dataset.`);
      }
    });
  });

  return warnings;
}

function downloadJson(filename, data) {
  const blob = new Blob([JSON.stringify(data, null, 2)], { type: "application/json" });
  const url = URL.createObjectURL(blob);
  const a = document.createElement("a");
  a.href = url;
  a.download = filename;
  a.click();
  URL.revokeObjectURL(url);
}

export default function LolDraftOptimizerApp() {
  const [players, setPlayers] = useState(() => {
    const saved = localStorage.getItem("lol-draft-players");
    return saved ? JSON.parse(saved) : DEFAULT_PLAYERS;
  });
  const [bans, setBans] = useState(() => localStorage.getItem("lol-draft-bans") || "");
  const [data, setData] = useState(() => {
    const saved = localStorage.getItem("lol-draft-data");
    return saved ? JSON.parse(saved) : SAMPLE_DATA;
  });
  const [topN, setTopN] = useState(10);
  const [importText, setImportText] = useState("");
  const [results, setResults] = useState(null);

  useEffect(() => {
    localStorage.setItem("lol-draft-players", JSON.stringify(players));
  }, [players]);

  useEffect(() => {
    localStorage.setItem("lol-draft-bans", bans);
  }, [bans]);

  useEffect(() => {
    localStorage.setItem("lol-draft-data", JSON.stringify(data));
  }, [data]);

  const datasetWarnings = useMemo(() => validatePlayers(players, data), [players, data]);
  const knownChampionCount = useMemo(() => Object.keys(data.champions || {}).length, [data]);
  const playerPoolUniverse = useMemo(() => uniqueChampionsInPlayers(players), [players]);

  const handlePlayerChange = (id, field, value) => {
    setPlayers((prev) => prev.map((p) => (p.id === id ? { ...p, [field]: value } : p)));
  };

  const runOptimizer = () => {
    setResults(generateBestComps(players, bans, data, Number(topN) || 10));
  };

  const importDataset = () => {
    try {
      const parsed = JSON.parse(importText);
      if (!parsed.champions || !parsed.synergy) {
        throw new Error("JSON must include champions and synergy keys.");
      }
      setData(parsed);
      setImportText("");
    } catch (err) {
      alert(`Import failed: ${err.message}`);
    }
  };

  const resetToSample = () => {
    setData(SAMPLE_DATA);
  };

  const exportWorkspace = () => {
    downloadJson("lol-draft-workspace.json", { players, bans, data, topN });
  };

  const importWorkspaceFile = (event) => {
    const file = event.target.files?.[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = () => {
      try {
        const parsed = JSON.parse(String(reader.result));
        if (parsed.players) setPlayers(parsed.players);
        if (typeof parsed.bans === "string") setBans(parsed.bans);
        if (parsed.data) setData(parsed.data);
        if (parsed.topN) setTopN(parsed.topN);
      } catch (err) {
        alert(`Workspace import failed: ${err.message}`);
      }
    };
    reader.readAsText(file);
  };

  return (
    <div className="min-h-screen bg-slate-950 text-slate-100 p-6 md:p-10">
      <div className="max-w-7xl mx-auto space-y-6">
        <div className="flex flex-col gap-4 md:flex-row md:items-end md:justify-between">
          <div>
            <div className="inline-flex items-center gap-2 rounded-full border border-slate-700 bg-slate-900/80 px-3 py-1 text-xs uppercase tracking-[0.2em] text-slate-300">
              <Swords className="h-3.5 w-3.5" />
              League of Legends Draft Optimizer
            </div>
            <h1 className="mt-3 text-3xl md:text-5xl font-semibold tracking-tight">
              Optimize the best 5-player comp after bans
            </h1>
            <p className="mt-3 max-w-3xl text-slate-300 text-sm md:text-base">
              Enter each player’s champion pool, add the enemy bans, then generate the highest-scoring team comps using pair synergies and team-structure bonuses.
            </p>
          </div>

          <div className="flex flex-wrap gap-2">
            <Button variant="secondary" onClick={runOptimizer} className="rounded-2xl">
              <Wand2 className="mr-2 h-4 w-4" />
              Run optimizer
            </Button>
            <Button variant="outline" onClick={exportWorkspace} className="rounded-2xl border-slate-700 bg-transparent">
              <Download className="mr-2 h-4 w-4" />
              Export workspace
            </Button>
            <label className="inline-flex cursor-pointer items-center rounded-2xl border border-slate-700 px-4 py-2 text-sm text-slate-200 hover:bg-slate-900">
              <Upload className="mr-2 h-4 w-4" />
              Import workspace
              <input type="file" accept="application/json" className="hidden" onChange={importWorkspaceFile} />
            </label>
          </div>
        </div>

        <div className="grid grid-cols-1 xl:grid-cols-3 gap-6">
          <div className="xl:col-span-2 space-y-6">
            <Card className="rounded-3xl border-slate-800 bg-slate-900/90 shadow-2xl shadow-slate-950">
              <CardHeader>
                <CardTitle className="flex items-center gap-2 text-xl">
                  <Users className="h-5 w-5" />
                  Player pools
                </CardTitle>
              </CardHeader>
              <CardContent className="space-y-4">
                {players.map((player) => (
                  <div key={player.id} className="grid grid-cols-1 md:grid-cols-12 gap-3 rounded-2xl border border-slate-800 bg-slate-950/60 p-4">
                    <div className="md:col-span-2">
                      <label className="text-xs uppercase tracking-widest text-slate-400">Role</label>
                      <Input
                        value={player.role}
                        onChange={(e) => handlePlayerChange(player.id, "role", e.target.value.toUpperCase())}
                        className="mt-1 rounded-2xl border-slate-700 bg-slate-900"
                      />
                    </div>
                    <div className="md:col-span-2">
                      <label className="text-xs uppercase tracking-widest text-slate-400">Player</label>
                      <Input
                        value={player.name}
                        onChange={(e) => handlePlayerChange(player.id, "name", e.target.value)}
                        className="mt-1 rounded-2xl border-slate-700 bg-slate-900"
                      />
                    </div>
                    <div className="md:col-span-8">
                      <label className="text-xs uppercase tracking-widest text-slate-400">Champion pool</label>
                      <Textarea
                        value={player.pool}
                        onChange={(e) => handlePlayerChange(player.id, "pool", e.target.value)}
                        className="mt-1 min-h-[84px] rounded-2xl border-slate-700 bg-slate-900"
                        placeholder="Comma-separated, e.g. Ahri, Orianna, Taliyah"
                      />
                    </div>
                  </div>
                ))}
              </CardContent>
            </Card>

            <Card className="rounded-3xl border-slate-800 bg-slate-900/90">
              <CardHeader>
                <CardTitle className="flex items-center gap-2 text-xl">
                  <ShieldBan className="h-5 w-5" />
                  Draft settings
                </CardTitle>
              </CardHeader>
              <CardContent className="grid grid-cols-1 md:grid-cols-12 gap-4">
                <div className="md:col-span-9">
                  <label className="text-xs uppercase tracking-widest text-slate-400">Banned champions</label>
                  <Textarea
                    value={bans}
                    onChange={(e) => setBans(e.target.value)}
                    className="mt-1 min-h-[100px] rounded-2xl border-slate-700 bg-slate-900"
                    placeholder="Comma-separated, e.g. Rakan, Orianna, Sejuani, Jinx, Nautilus"
                  />
                </div>
                <div className="md:col-span-3 space-y-4">
                  <div>
                    <label className="text-xs uppercase tracking-widest text-slate-400">Number of results</label>
                    <Input
                      type="number"
                      min={1}
                      max={50}
                      value={topN}
                      onChange={(e) => setTopN(e.target.value)}
                      className="mt-1 rounded-2xl border-slate-700 bg-slate-900"
                    />
                  </div>
                  <Button onClick={runOptimizer} className="w-full rounded-2xl">
                    Generate comps
                  </Button>
                </div>
              </CardContent>
            </Card>

            <Card className="rounded-3xl border-slate-800 bg-slate-900/90">
              <CardHeader>
                <CardTitle className="text-xl">Dataset manager</CardTitle>
              </CardHeader>
              <CardContent>
                <Tabs defaultValue="overview" className="w-full">
                  <TabsList className="grid w-full grid-cols-3 rounded-2xl bg-slate-950">
                    <TabsTrigger value="overview">Overview</TabsTrigger>
                    <TabsTrigger value="import">Import JSON</TabsTrigger>
                    <TabsTrigger value="sample">Sample data</TabsTrigger>
                  </TabsList>

                  <TabsContent value="overview" className="mt-4 space-y-4">
                    <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
                      <div className="rounded-2xl border border-slate-800 p-4 bg-slate-950/60">
                        <div className="text-sm text-slate-400">Known champions</div>
                        <div className="mt-1 text-3xl font-semibold">{knownChampionCount}</div>
                      </div>
                      <div className="rounded-2xl border border-slate-800 p-4 bg-slate-950/60">
                        <div className="text-sm text-slate-400">Unique champs in pools</div>
                        <div className="mt-1 text-3xl font-semibold">{playerPoolUniverse.length}</div>
                      </div>
                      <div className="rounded-2xl border border-slate-800 p-4 bg-slate-950/60">
                        <div className="text-sm text-slate-400">Synergy pairs</div>
                        <div className="mt-1 text-3xl font-semibold">{Object.keys(data.synergy || {}).length}</div>
                      </div>
                    </div>

                    {playerPoolUniverse.length > 0 && (
                      <div className="rounded-2xl border border-slate-800 p-4 bg-slate-950/60">
                        <div className="text-sm text-slate-400 mb-2">Champion names currently in pools</div>
                        <div className="flex flex-wrap gap-2">
                          {playerPoolUniverse.map((champ) => (
                            <Badge key={champ} variant="secondary" className="rounded-full bg-slate-800 text-slate-200">
                              {champ}
                            </Badge>
                          ))}
                        </div>
                      </div>
                    )}
                  </TabsContent>

                  <TabsContent value="import" className="mt-4 space-y-4">
                    <Alert className="border-amber-700/40 bg-amber-950/30 text-amber-100">
                      <AlertDescription>
                        Paste champion metadata and synergy scores in JSON format. This is the part you can wire to your own exported stats source.
                      </AlertDescription>
                    </Alert>
                    <Textarea
                      value={importText}
                      onChange={(e) => setImportText(e.target.value)}
                      className="min-h-[240px] rounded-2xl border-slate-700 bg-slate-950"
                      placeholder='{
  "champions": { "Ahri": { "roles": ["MID"], "tags": ["pick", "magic"] } },
  "synergy": { "Ahri|Sejuani": 7.2 }
}'
                    />
                    <div className="flex gap-2">
                      <Button onClick={importDataset} className="rounded-2xl">Load dataset</Button>
                      <Button variant="outline" onClick={() => downloadJson("lol-sample-data.json", SAMPLE_DATA)} className="rounded-2xl border-slate-700 bg-transparent">
                        Download sample schema
                      </Button>
                    </div>
                  </TabsContent>

                  <TabsContent value="sample" className="mt-4 space-y-4">
                    <div className="rounded-2xl border border-slate-800 p-4 bg-slate-950/60 text-sm text-slate-300">
                      The bundled sample data is intentionally small. It demonstrates the optimizer logic, but for production use you should replace it with a broader champion + synergy dataset.
                    </div>
                    <Button variant="outline" onClick={resetToSample} className="rounded-2xl border-slate-700 bg-transparent">
                      <RefreshCcw className="mr-2 h-4 w-4" />
                      Reset dataset to sample
                    </Button>
                  </TabsContent>
                </Tabs>
              </CardContent>
            </Card>
          </div>

          <div className="space-y-6">
            <Card className="rounded-3xl border-slate-800 bg-slate-900/90">
              <CardHeader>
                <CardTitle className="text-xl">Validation</CardTitle>
              </CardHeader>
              <CardContent className="space-y-3">
                {datasetWarnings.length === 0 ? (
                  <Alert className="border-emerald-700/40 bg-emerald-950/30 text-emerald-100">
                    <AlertDescription>
                      No dataset mismatches detected for the current pools.
                    </AlertDescription>
                  </Alert>
                ) : (
                  <ScrollArea className="h-[220px] rounded-2xl border border-slate-800 bg-slate-950/60 p-4">
                    <div className="space-y-2 text-sm text-amber-100">
                      {datasetWarnings.map((warning, idx) => (
                        <div key={idx} className="rounded-xl border border-amber-700/30 bg-amber-950/30 p-3">
                          {warning}
                        </div>
                      ))}
                    </div>
                  </ScrollArea>
                )}
              </CardContent>
            </Card>

            <Card className="rounded-3xl border-slate-800 bg-slate-900/90">
              <CardHeader>
                <CardTitle className="flex items-center gap-2 text-xl">
                  <Trophy className="h-5 w-5" />
                  Optimizer results
                </CardTitle>
              </CardHeader>
              <CardContent>
                {!results ? (
                  <div className="rounded-2xl border border-dashed border-slate-700 p-8 text-center text-sm text-slate-400">
                    Run the optimizer to generate the best team compositions.
                  </div>
                ) : results.error ? (
                  <Alert className="border-red-700/40 bg-red-950/30 text-red-100">
                    <AlertDescription>{results.error}</AlertDescription>
                  </Alert>
                ) : (
                  <div className="space-y-4">
                    <div className="rounded-2xl border border-slate-800 bg-slate-950/60 p-4 text-sm text-slate-300">
                      Enumerated <span className="font-semibold text-white">{results.totalEnumerated}</span> valid unique-champion comps.
                    </div>
                    <ScrollArea className="h-[780px] pr-3">
                      <div className="space-y-4">
                        {results.results.map((result, index) => (
                          <div key={index} className="rounded-2xl border border-slate-800 bg-slate-950/70 p-4">
                            <div className="flex items-start justify-between gap-4">
                              <div>
                                <div className="text-xs uppercase tracking-[0.2em] text-slate-400">Rank #{index + 1}</div>
                                <div className="mt-1 text-2xl font-semibold">Score {result.score}</div>
                              </div>
                              <Badge className="rounded-full bg-indigo-600 hover:bg-indigo-600">Premium comp</Badge>
                            </div>

                            <Separator className="my-4 bg-slate-800" />

                            <div className="space-y-3">
                              {ROLE_ORDER.map((role) => {
                                const pick = result.comp.find((x) => x.role === role) || result.comp.find((x) => x.role === role.toUpperCase());
                                if (!pick) return null;
                                return (
                                  <div key={role} className="flex items-center justify-between rounded-xl border border-slate-800 px-3 py-2">
                                    <div>
                                      <div className="text-xs uppercase tracking-widest text-slate-400">{pick.role}</div>
                                      <div className="font-medium text-white">{pick.playerName}</div>
                                    </div>
                                    <div className="text-right">
                                      <div className="text-lg font-semibold">{pick.champion}</div>
                                    </div>
                                  </div>
                                );
                              })}
                            </div>

                            <div className="mt-4">
                              <div className="text-xs uppercase tracking-widest text-slate-400 mb-2">Why it scores well</div>
                              <div className="flex flex-wrap gap-2">
                                {result.details.length ? result.details.map((detail, i) => (
                                  <Badge key={i} variant="secondary" className="rounded-full bg-slate-800 text-slate-200 whitespace-normal py-1">
                                    {detail}
                                  </Badge>
                                )) : (
                                  <Badge variant="secondary" className="rounded-full bg-slate-800 text-slate-200">
                                    Neutral baseline comp
                                  </Badge>
                                )}
                              </div>
                            </div>
                          </div>
                        ))}
                      </div>
                    </ScrollArea>
                  </div>
                )}
              </CardContent>
            </Card>
          </div>
        </div>
      </div>
    </div>
  );
}
