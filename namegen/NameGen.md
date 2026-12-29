---
name: Library/Repository/happyclayton/silverbullet-libraries/namegen/NameGen.md
tags: meta/library
---
A fantasy name generator - ideal for use by RPG GMs using Silverbullet live for their notes.
Use command palette NameGen: Generate Name or /NameGen: Generate Name (or /ng for short) - you'll be prompted with an autocomplete list for ancestry and gender (e.g. dwarf female, elf male.) A randomly generated name will be inserted for you! 

Your players will never know that wasn't pre-prepared (and you won't forget to write the name down!)

This is a single-file SilverBullet Space Lua port of [LukeMS/lua-namegen](https://github.com/LukeMS/lua-namegen) with 56 built-in generator sets.

All generator sets are embedded directly in this file and lazy-parsed on first use (zero parsing at startup / `System: Reload`). Optionally, any `.md` pages placed under `Library/NameGen/Data/` will also be discovered and override/extend the built-in sets.

## Usage

* **Command Palette:** `NameGen: Generate Name` (or `NameGen: Clear Cache`)
* **Slash command:** `/namegen` (alias: `/ng`)
* **Lua API:**
  * `namegen.get_sets()` — returns a sorted list of available set names
  * `namegen.generate(name)` — generates a name from the named set (lazy-loads on first call)
  * `namegen.generate_custom(name, rule)` — generates a name using a custom rule string
  * `namegen.exhaust_set(name)` — returns all possible names for a set
  * `namegen.exhaust_rules(name)` — returns all expanded plain rules for a set
  * `namegen.clear_cache()` — clears parsed sets and discovered index

## License

MIT License — Copyright (c) 2017 Lucas Siqueira, Copyright (c) 2026 Benjamin Clayton.

```space-lua
-- ======================
--  RANGED TABLE
-- ======================

local RangedTable = {}
RangedTable.__index = RangedTable

local function cmp_number(k, t)
    for i = 1, #t do
        local entry = t[i]
        local range, v = entry[1], entry[2]
        if k >= range[1] and k <= range[2] then
            return v
        end
    end
end

local function cmp_group(k, t)
    for i = 1, #t do
        local entry = t[i]
        local group, v = entry[1], entry[2]
        for j = 1, #group do
            if k == group[j] then
                return v
            end
        end
    end
end

function RangedTable.new(t)
    local instance = setmetatable({}, RangedTable)
    instance.ranges = {}
    instance.max = 0
    for i = 1, #t do
        instance.ranges[#instance.ranges + 1] = t[i]
    end
    instance:normalize()
    return instance
end

function RangedTable:get(k)
    local cmp = type(k) == "number" and cmp_number or cmp_group
    return cmp(k, self.ranges)
end

function RangedTable:keys()
    local i = 0
    return function()
        i = i + 1
        return self.ranges[i] and self.ranges[i][1] or nil
    end
end

function RangedTable:items()
    local i = 0
    return function()
        i = i + 1
        return self.ranges[i] and self.ranges[i][1] or nil,
               self.ranges[i] and self.ranges[i][2] or nil
    end
end

function RangedTable:values()
    local i = 0
    return function()
        i = i + 1
        return self.ranges[i] and self.ranges[i][2] or nil
    end
end

function RangedTable:choice()
    return self:get(math.random(1, self.max))
end

function RangedTable:size()
    return #self.ranges
end

function RangedTable:normalize()
    local normalized = {}
    local sum = 1
    local range
    for i = 1, #self.ranges do
        local entry = self.ranges[i]
        local chance = entry[1]
        local content = entry[2]
        if type(chance) == "number" then
            range = chance
        elseif #chance == 1 then
            range = chance[1]
        elseif type(chance[1]) == "string" then
            return
        else
            range = chance[2] - chance[1] + 1
        end
        normalized[#normalized + 1] = { { sum, sum + range - 1 }, content }
        sum = sum + range
    end
    self.ranges = normalized
    self.max = sum - 1
end

-- ======================
--  CONSTANTS & STATE
-- ======================

local DATA_PREFIX = "Library/NameGen/Data/"
local DEBUG = false
local MAX_ATTEMPTS = 100

namegen = {
    _VERSION = "LuaNameGen (SilverBullet Space Lua single-file port) v4.0.0",
    _DESCRIPTION = "A fantasy name generator library for SilverBullet",
    _URL = "https://github.com/LukeMS/lua-namegen",
}

-- Cached parsed generator definitions, keyed by set name
local namegen_generators_list = {}
-- Cached mapping of set name -> { kind = 'embedded'|'page', value = ... } (built lazily)
local set_sources = nil

-- ======================
--  UTILITIES
-- ======================

local function split(str)
    local t = {}
    for v in string.gmatch(str:gsub(",", ""), "%S+") do
        t[#t + 1] = v
    end
    return t
end

local function ng_debug(str, ...)
    if DEBUG == true then
        if select("#", ...) > 0 then
            print(string.format(str, ...))
        else
            print(str)
        end
    end
end

local function extract_cfg_text(page_text)
    local blocks = {}
    for block in string.gmatch(page_text, "```namegen[ \t]*\r?\n(.-)\r?\n```") do
        blocks[#blocks + 1] = block
    end
    if #blocks > 0 then
        return table.concat(blocks, "\n")
    end
    return page_text
end

local function basename(page_path)
    return string.match(page_path, "([^/]+)$") or page_path
end

-- ======================
--  PARSERS
-- ======================

local function parse_rules(rules)
    local rules_weight = {}
    local rule_pattern = [[^%%*(%d*)(%S+)]]
    for _, v in pairs(rules) do
        local chance, rule = string.match(v, rule_pattern)
        ng_debug([[chance: "%s", rule: "%s"]], tostring(chance), tostring(rule))
        chance = chance == "" and 100 or tonumber(chance)
        rules_weight[#rules_weight + 1] = { chance, rule }
    end
    return RangedTable.new(rules_weight)
end

local function parse_property(name, value, parser_data)
    local v = name == "name" and value or split(value)
    if name == "name" then
        ng_debug([[parse_property: "%s"]], value)
        parser_data["name"] = v
    elseif name == "syllablesStart" then
        parser_data["start"] = v
    elseif name == "syllablesMiddle" then
        parser_data["middle"] = v
    elseif name == "syllablesEnd" then
        parser_data["end"] = v
    elseif name == "syllablesPre" then
        parser_data["pre"] = v
    elseif name == "syllablesPost" then
        parser_data["post"] = v
    elseif name == "phonemesVocals" then
        parser_data["vocals"] = v
    elseif name == "phonemesConsonants" then
        parser_data.consonants = v
    elseif name == "rules" then
        parser_data["rules"] = parse_rules(v)
    elseif name == "illegal" then
        parser_data.illegal = split(string.lower(value))
    else
        local cg = string.match(name, "^customGroup(%a)")
        if cg then
            parser_data["cg" .. cg:lower()] = v
        else
            ng_debug("parse_property else: %s", tostring(name))
            return false
        end
    end
    return true
end

local function parse_text(text)
    ng_debug("starting parse_text")
    local data = nil
    local name_pattern = [[name ?"(.+)" ?{]]
    local property_pattern = [[ +(.+) = "(.+)"]]
    local end_body_pattern = [[}]]
    local loaded_names = {}

    local body = false
    for line in string.gmatch(text, "[^\r\n]+") do
        local name = string.match(line, name_pattern)
        if name ~= nil then
            namegen_generators_list[name] = {}
            data = namegen_generators_list[name]
            parse_property("name", name, data)
            loaded_names[#loaded_names + 1] = name
            body = true
        elseif body == true then
            if string.match(line, end_body_pattern) then
                body = false
            else
                local prop_name, value = string.match(line, property_pattern)
                if prop_name and value then
                    parse_property(prop_name, value, data)
                end
            end
        end
    end
    ng_debug("ending parse_text")
    return loaded_names
end

local embedded_cfgs = {
    ["aasimar female"] = [[
name "aasimar female" {

    customGroupA = "Adan Asan Jasan Palant Sarnat Valmar Adrast Asarn Jasarm Palor Solar Valnar Alant Astar Javral Raman Talan Valnor Amad Atar Kalad Ranal Talar Valon Aman Atlan Kalar Ranar Talas Valor Amar Avar Kalas Rasan Talon Vanar Amars Avlant Kalast Ravan Taran Varal Amart Avral Kasal Samar Taval Varam Ansam Jalan Katarn Saran Valant Varan Arad Jalkar Kaval Sarat Valar Varat Aram Jaran Klaron Sardan Valdor Vardar Aran Jasal Palad Sardar Valkar Voltar"

    customGroupB = "adan asan jasan palant sarnat valmar adrast asarn jasarm palor solar valnar alant astar javral raman talan valnor amad atar kalad ranal talar valon aman atlan kalar ranar talas valor amar avar kalas rasan talon vanar amars avlant kalast ravan taran varal amart avral kasal samar taval varam ansam jalan katarn saran valant varan arad jalkar kaval sarat valar varat aram jaran klaron sardan valdor vardar aran jasal palad sardar valkar voltar"

    syllablesPre = "Ar Sar Tar Var Jal Kal Pal Ral Tal"

    syllablesPost = "el en er es et eth eth eth enth eleth ereth eseth"

    customGroupC = "Ar Da Drin Ime Ma Ni Ni On Rhi Val"
    customGroupD = "ken sinoe vina ma sah sozi jena ramou drea alla tyra"
    customGroupE = "Arken, Arsinoe, Davina, Drinma, Imesah, Masozi, Nijena, Niramour, Ondrea, Rhialla, Valtyra"

    rules = "$A$p, %10$P-$B, %50$C$D, %50$P$D, %50$C$p, %25$E"
}
]],
    ["aasimar male"] = [[
name "aasimar male" {

    customGroupA = "Adan Adrast Alant Amad Aman Amar Amars Amart Ansam Arad Aram Aran Asan Asarn Astar Atar Atlan Avar Avlant Avral Jalan Jalkar Jaran Jasal Jasan Jasarm Javral Kalad Kalar Kalas Kalast Kasal Katarn Kaval Klaron Palad Palant Palor Raman Ranal Ranar Rasan Ravan Samar Saran Sarat Sardan Sardar Sarnat Solar Talan Talar Talas Talon Taran Taval Valant Valar Valdor Valkar Valmar Valnar Valnor Valon Valor Vanar Varal Varam Varan Varat Vardar Voltar"

    customGroupB = "adan adrast alant amad aman amar amars amart ansam arad aram aran asan asarn astar atar atlan avar avlant avral jalan jalkar jaran jasal jasan jasarm javral kalad kalar kalas kalast kasal katarn kaval klaron palad palant palor raman ranal ranar rasan ravan samar saran sarat sardan sardar sarnat solar talan talar talas talon taran taval valant valar valdor valkar valmar valnar valnor valon valor vanar varal varam varan varat vardar voltar"

    syllablesPre = "Ar Sar Tar Var Jal Kal Pal Ral Tal"

    syllablesPost = "al an ar as at ath ath ath anth athal athar athas"

    customGroupC = "Ar Bel Cer Cron E Il Mau O Pa Tu Zai"
    customGroupD = "itian tin nan wier ran amin dril krin rant ral gan"
    customGroupE = "Aritian, Beltin, Cernan, Cronwier, Eran, Ilamin, Maudril, Okrin, Parant, Tural, Wyran, Zaigan"

    rules = "$A$p, %10$P-$B, %50$C$D, %50$P$D, %50$C$p, %25$E"
}
]],
    ["catfolk female"] = [[
name "catfolk female" {

    syllablesPre = "A Du Ho Ji Mi Siphe Ti"

    customGroupA = "Lirr Liss Lith Lyau Mau Meer Mew Miah Miau Mihr Mirr Miu Purrh Saf Sash Serr Sfee Shah Sharr Shau Shee Sheer Shim Shurr Siyth Slif Swish Syau"

    customGroupB = "niri lele lyau mau mew miah miau mihr mirr miu purrh saf sash serr sfee shah sharr shau shee sheer shim shurr siyth slif swish syau"

    customGroupC = "lin lyan lyar lah lirr liss lith meer y yer"

    phonemesVocals = "a e i"

    rules = "$P$B, $P$C$v, $A$B, $A$C$v"
}
]],
    ["catfolk male"] = [[
name "catfolk male" {

    syllablesPre = "Car Dre Fer Ger Nyk Rou Zith"

    customGroupA = "Lirr Liss Lith Lyau Mau Meer Mew Miah Miau Mihr Mirr Miu Purrh Saf Sash Serr Sfee Shah Sharr Shau Shee Sheer Shim Shurr Siyth Slif Swish Syau"

    syllablesPost = "ruth wan us ran tan gar embe lirr liss lith lyau mau meer mew miah miau mihr mirr miu purrh saf sash serr sfee shah sharr shau shee sheer shim shurr siyth slif swish syau"

    rules = "$P$p, $A$p"
}
]],
    ["dragon female"] = [[
name "dragon female" {

    customGroupA = "Abra Har Phrixu Adastra Helio Porphyro Adra Huro Pyra Anca Iul Rhada Andra Jalan Rhe Arag Jarzem Rhodo Archo Jazra Rau Atra Jurga Sar Bar Keruxa Sarcu Bara Kralka Sarda Beru Lazulo Scarva Bhakri Majuri Sidereo Bia Malacho Skhia Bra Mar Sulchru Brado Marmora Tchalcedo Brima Melkar Tchazar Cadra Orgra Trocho Chro Ouro Vra Chryso Perido Zalar Glau Phoro Zerul"

    customGroupB = "bradaxis calchaxis cordaxis lagonis malaxis manthysa mordaxis nadralix naluxis neriaxis phylaxis voraxis vorunga xenoris zuthraxis zzebraxis zzemalis bazia borossa mandrossa"

    rules = "$A$B"
}
]],
    ["dragon male"] = [[
name "dragon male" {

    customGroupA = "Abra Har Phrixu Adastra Helio Porphyro Adra Huro Pyra Anca Iul Rhada Andra Jalan Rhe Arag Jarzem Rhodo Archo Jazra Rau Atra Jurga Sar Bar Keruxa Sarcu Bara Kralka Sarda Beru Lazulo Scarva Bhakri Majuri Sidereo Bia Malacho Skhia Bra Mar Sulchru Brado Marmora Tchalcedo Brima Melkar Tchazar Cadra Orgra Trocho Chro Ouro Vra Chryso Perido Zalar Glau Phoro Zerul"

    customGroupB = "bazius boros bradax calchax cordax lagon malax mandros manthys mordax nadral nalux neriax phylax vorax vorung xenor zuthrax zzebrax zzemal"

    rules = "$A$B"
}
]],
    ["drow female"] = [[
name "drow female" {

    customGroupA = "Bal Bel Ber Bur Char Chor Col Cy De Div Dol Dor Dri Drom Dul Dur Eil Ek En Er Gon Gul Il Im Ins Ist Jeg Jend Jer Joh Jys Kil Lil Los Lul Mab Mar Maz Mer Mez Mol Mor Nor Noth Ol Ty Ul Vo"

    customGroupB = "ci lel mar myr ne nel nil no nyl rel rha ru sab sin sul sus tel tul ver vil vir vril yas olg on or org oth pan pel por sek sol sun ten thal tor torm um va vek vol vor yel yol ys"

    customGroupC = "bra dyl el en er h id il is lav len lev lin liv lun pel pir r ra ral ril rin sin syl"

    customGroupD = "an bra dra deil dril ene hel ia il iln ira istra ith is iza lin lya na niss ra rin sil th tra via vra vril"

    rules = "$A$80B$20C$D, $A$80B$20C$D"
}
]],
    ["drow male"] = [[
name "drow male" {

    customGroupA = "Ar Bal Ber Bur Char Chor Col De Div Dol Dor Dri Dro Drom Dul Dur Eil Ek En Er Fi Gon Gul Im Ins Ist Jeg Jend Jer Jys Ka Kil Lil Lul Mab Mar Maz Mer Mez Mi Mir Mol Mor Nor Noth Ol Phar Sy Z"

    customGroupB = "ca el myr ne nel nil no nox nyl rel rha ru ry sab sin sul sus tel tul ver vic vil vir vril yas olg on or ov org oth pan pel por ren ry sek sol sun ten thal tor torm vek vol vor yel yol zt"

    customGroupC = "dyl di el en er id il is lav len lev lin liv mo pel pir ra ral ril rin sin syl"

    customGroupD = "ald eld er id in ild ird lim naz nid nil nim red rid rim riv ul uld urn vid vim vir viz"

    rules = "$A$80B$20C$D, $A$80B$20C$D"
}
]],
    ["dwarf female"] = [[
name "dwarf female" {

    syllablesStart = "A, Al, An, Ar, Ba, Ban, Bi, Bo, Bom, Co, Da, Dan, Dar, De, Di, Do, Du, Due, Duer, Dwa, Fa, Fal, Fari, Fe, Feri, Fi, Fre, Fri, Fu, Fun, Ga, Gar, Gim, Glo, Go, Gom, Gro, Gwar, He, Ib, In, Ja, Jor, Ka, Ki, Kil, Li, Lo, Ma, Me, Mi, Mar, Na, Nal, O, Ras, Re, Rel, Ren, Ri, Ro, Sen, Si, Ta, Tar, Tel, Thi, Tho, Thon, Thra, Tor, Ve, Von, We, Wer, Yen, Yur, Za"
    syllablesEnd = "al, ali, ba, bida, bra, ca, da, den, deth, di, dy, ev, fra, gra, gret, hild, iess, ka, kala, la, laani, li, lona, ma, mae, mala, na, nda, nka, nuda, ov, ra, ryn, si, ta, tala, tha, tu, tuna, vada, vara, via, ya"
    syllablesMiddle = "Dapith, Oleden, Myanden, Herev, Apith, Rilinda, Farirav, Kazda, Farishan, Olivia, Hanavia, Farika, Zazda, Ferili, Neradal, Neraryn, Heshan, Kelaja, Narapith, Seha, Herav, Zeshan, Brarinda, Tegna, Henda, Hananna, Olina, Kelanna, Nagrun, Narta, Nerana, Nala, Keli, Oleli, Hananden, Minden, Oleka, Kalalinda, Zarav, Keladen, Kalalinden, Marav, Kedal, Farida, Lischa, Oligrun, Tegna, Henden, Conna, Zegrun, Jegna, Oliden, Olirvia, Taja, Dalinda, Farigna, Nararra, Nanden, Fepith, Anka, Arinda, Herra, Myalsi, Fariha, Gigmen, Gliva, Hlamus, Thagma, Glelra, Dorulmion, Fraflera, Nivenna, Nagnon, Flagha, Hefra, Nagna, Ghodreva, Didfa, Bhalna, Sundus, Merdris, Firnordran, Mhenufna, Flosen, Gladfan, Selma, Flenglamhann, Mhindiodra, Fredrotha, Hralna, Glelra, Flagnimra, Bhimdumna, Stanijana, Velenka, Tinia, Grodmila, Moragny, Velidrun, Silenka, Darizdana, Levara, Kadomia, Dobrigny, Mamira, Janirigg, Bohumira, Mimhildr, Danhildr, Rosivana, Granna, Gumbla, Boghild, Dedandi, Simhildr, Bogna, Stavana, Jarka, Svaritza, Danitka, Hirinka, Melivara, Staniska, Velina, Veruska, Odrun, Nevegny, Bemiana, Grorzanna, Dobrotka, Raruna, Svalena, Barirana, Drardandi, Velilica, Madomira, Veliritza, Tulenka, Brygrun, Bisedandi, Medda, Nevedomia, Mystmyl, Tiznura, Kaitria, Bralleniss, Arsael, Ranselle, Missora, Edsyl, Lesthel, Runnar, Lassleen, Ketnas, Lasryn, Randelle, Mislen, Taznia, Bronthiel, Brolmora, Bonsora, Nassmyla, Bylthiel, Lyeslyl, Brynglian, Runryn, Bellenar, Einva, Rynmera, Gemnyl, Brannys, Brilleras, Arrielle, Bretrielle, Mystri, Brenniss, Tizrin, Mistrin, Naerbera, Dearwin, Jinvan, Kathsyl, Nyswaen, Lysvia, Naerri, Tyshwyn, Bryndora, Mysria, Tisnan, Gemdeth, Mystlin"
    rules = "$s$e, %20$m"
    illegal = "dueal, frefra, grogret"
}
]],
    ["dwarf male"] = [[
name "dwarf male" {

    syllablesStart = "A, An, Ba, Bi, Bo, Bom, Bon, Da, Dan, Dar, De, Do, Du, Due, Duer, Dwa, Fa, Fal, Fi, Fre, Fun, Ga, Gal, Gar, Gam, Gim, Glo, Go, Gom, Gro, Gwar, Ib, Jor, Ka, Ki, Kil, Lo, Mar, Na, Nal, O, Ras, Ren, Ro, Ta, Tar, Tel, Thi, Tho, Thon, Thra, Tor, Von, We, Wer, Yen, Yur"
    syllablesEnd = "bil, bin, bur, char, den, dir, dur, fri, fur, in, li, lin, mil, mur, ni, nur, ran, ri, ril, rimm, rin, thur, tri, ulf, un, ur, vi, vil, vim, vin, vri"
    syllablesMiddle = "Darerhan, Sidgroick, Strodreac, Dwoddig, Reiteam, Ellatin, Snaled, Dwoggamri, Gloridrick, Thakhuid, Whurgick, Hotdram, Hatgral, Raldrous, Thrazzod, Nastrouck, Matel, Thaggat, Gaggeam, Fiserlun, Nesdrer, Strorferlun, Grulgrunri, Noravarlum, Brursunli, Ovrom, Tulgeack, Mugrud, Nuldrous, Wefrog, Hoddorlug, Loldrorlun, Durindrolin, Yugnotum, Tustrid, Eldrerlug, Sirgud, Brunulir, Nesgrorlug, Katrorlun, Bustarlig, Dhovumri, Dalodgruc, Novuk, Fikrig, Kitmuik, Jadgrulir, Nosdror, Gokkolir, Skassoc, Reidil, Groudgreck, Tusseack, Vatdrad, Reikrumin, Kuverlun, Thimnok, Samratin, Nusim, Grarorli, Skorruil, Doraraem, Skostumin, Borhec, Glorirdrumi, Thralumlir, Alfozami, Darethog, Daloggath, Krorrumri, Krorhur, Mangrac, Groostroun, Dhozolir, Yongroun, Brughoud, Glasseac, Alfoleak, Wekdrotum, Grumaed, Dandrum, Darekkurim, Kuker, Brutram, Throkhatin, Londaeth, Aldrud, Vordromli, Brammumi, Hoursumir, Bornaeth, Ararharlig, Brammerlun, Nugnolim, Hethouk, Vazzomi, Damdig, Nugnumri, Braznumlin, Boddorlum, Figin, Volso, Jervil, Mintek, Pyrgor, Denegar, Dwyrand, Anseck, Rendal, Jurkin, Leron, Lurin, Garav, Emryris, Vagrin, Telin, Frakin, Katan, Worlin, Nevinar, Daitrak, Evetin, Gartekel, Bukin, Minus, Vedel, Pilanz, Pionek, Thagan, Hirtek, Bevaris, Orren, Bereg, Banderel, Bhevin, Velkias, Piovil, Gwilin, Meka, Varrin, Loirkel, Firtag, Enka, Triarol, Pythy, Piord, Fraron, Luram, Pyrrik, Tobor, Fag, Nu, Frord, Svathes, Ukksvuknau, Fralmirdeokk, Driend, Skark, Svun, Graunnirm, Ormaldn, Ruknarand, Raldn, Kvug, Hokig, Flidga, Horranderst, Grendfenni, Dragneknoldn, Eog, Gru, Skarn, Morgir, Skitheik, Driethmeigim, Frundfiekreord, Hveothmulmis, Bleig, Eirst, Varn, Blidgok, Htuthmau, Glot, Dwolin, Hath, Hatum, Geak, Dareled, Assorli, Bolgunli, Dalosgrer, Nafarlun, Naek, Konlir, Wimli, Runri, Weak, Throkgrotir, Thorgatin, Hurdug, Toregnotum, Dhorgun, Lorlun, Glaec, Foum, Fun, Glomli, Toresosi, Nedgroli, Umirbouc, Rutronlir, Doufack, Rag, Kaed, Lur, Tog, Throut, Fibroir, Jammur, Tharsotum, Kotdrom, Khougraeck, Wel, Halin, Deas, Hug, Thig, Khourhum, Dourborlug, Utgrumi, Bumrig, Thardunli, Brofrir, Thusam, Danrun, Nabek, Nerbur, But, Drait, Kraide, Tak, Mim, Brindem, Krombom, Mulin, Molbem, Krolven, Dwida, Throfu, Thefu, Broiba, Kaku, Drofer, Gilin, Damir, Krifrek, Krorvin, Flit, Frun, Kroini, Naid, Dwoit, Denir, Lamak, Kralbem, Fulbik, Lelvim, Gruk, Bod, Nade, Dail, Thoiti, Brilbum, Flafen, Nemlum, Marlon, Tolbek, Maidu, Khaime, Gub, Krob, Frel, Orvalik, Zilon, Zibrad, Statek, Danat, Prodalf, Bozhirban, Straarce, Orvamard, Dozidar, Madik, Daborek, Krasihdan, Viros, Milojidar, Tyhumer, Jarorlin, Bedim, Odesimir, Catomir, Thorin, Orvan, Odiros, Radigo, Stanirlin, Bohuser, Vidarr, Straabrin, Dalon, Cahos, Bogodek, Dazen, Bunek, Gurlin, Budigomil, Njolek, Bozhidinn, Zegotin, Mizydar, Zegoy, Dalirvan, Golovan, Ogniran, Zeliban, Kazindri, Dalovan, Bistan, Kregumil, Zizen, Thozydar, Grammir, Kromthran, Thurrik, Hurmur, Amgrun, Bhalthrun, Hjolnom, Urmgurn, Tharnus, Brumryl, Amnik, Kramrim, Kardur, Mordir, Thulnur, Hjolkom, Belmyr, Ummun, Grynyl, Dulmun, Hurnik, Hjulkom, Kramdahr, Balbek, Darmur, Therdek, Berdahr, Kharrom, Gulram, Thermun, Doldor, Tykam, Kargrom, Thaldek, Gramthrun, Rottharn, Karthrum, Emkom, Hjolmond, Belmun, Bendahr, Daergrum, Morrum, Ragthran, Hjulgurn, Khardus, Bannar, Tykohm, Regrigg, Fardal, Bhalmiir, Gremryl, Bharkuhm, Mordrus, Bramman, Hargurn, Hjoldek, Thytharn, Kramrigg, Thalrim, Tharduhr, Thalmund, Tharnur, Bannom, Umrig, Daergrim, Kramthran, Darnar, Fargrim, Fariggs, Hulmyr, Bhelren, Hjolgrim, Daermor, Therdur, Bergarn, Bunmund, Hjalmiir, Thormyl, Vonmin, Armkyl, Adgarn, Malkum, Hjaldrus, Hjoldram, Thulrigg, Bhelrom, Doladin, Daermond, Randar, Ragdrus, Armrom, Bromdren, Griliggs, Gramrik, Karman, Ummin, Tormiir, Toriggs, Tordahr"
    rules = "$s$e, %20$m"
    illegal = "rur, ueu"
}
]],
    ["dwarf surname"] = [[
name "dwarf surname" {

    //1st set - smith & Mr.Muscle surnames
    syllablesPre = "Boulder, Bronze, Coal, Copper, Gem, Gold, Granite, Hammer, Iron, Marble, Metal, Mithril, Rock, Steel, Stone, Thunder"
    syllablesPost = "bender, breaker, carver, club, crusher, cutter, digger, fist, foot, forger, heart, miner, smasher, smith"

    //2nd set - warrior surnames
    syllablesStart = "Bear, Boar, Dragon, Giant, Gnome, Goblin, Elf, Ettin, Foe, Giant, Kobold, Ogre, Orc, Spider, Troll, Wolf, Wyvern"
    syllablesEnd = "bane, basher, -Battler, -Beheader, boxer, burner, butcher, choker, cleaver, crusher, cutter, doom, eater, -Executioner, -Fighter, -Garrotter, -Grappler, gutter, hammer, kicker, killer, mauler, masher, puncher, ripper, slasher, slayer, slicer, smasher, -Strangler, striker, -Wrestler"

    //3rd set - heroic and general
    phonemesVocals = "Black, Blood, Bronze, Cold, Fair, Fiery, Fire, Firm, Golden, Grey, Hard, Ice, Iron, Mithril, Moon, Noble, Oak, Onyx, Red, Silver, Steel, Stone, Strong, Thunder, White"
    phonemesConsonants = "axe, beard, belly, blade, brand, chest, cheek, finger, fist, foot, hair, hammer, hand, head, heart, hood, mace, pick, pike, shield, spear, spike, sword"
    rules = "$P$p, $s$e, $v$c"
}
]],
    ["elf female"] = [[
name "elf female" {

    syllablesMiddle = "Alvaerele, Aenwyn, Sariandi, Hacathra, Yaereene, Lixiss, Shanyrria, Faraine, Filauria, Nephenee, Elanil, Soliania, Eirika, Alaglossa, Vestele, Sheedra, Elmyra, Lyndis, Eloen, Iythronel, Elanalue, Falenas, Symrustar, Esta, Pyria, Tsarra, Arielimnda, Deularla, Rubrae, Wynnter, Eloimaya, Darunia, Delshandra, Viansola, Cyithrel, Amlaruil, Liluth, Caerthynna, Lura, Lyra, Chandrelle, Nushala, Bellaluna, Bellaluna, Keishara, Saria, Esyae, Faraine, Morgwais, Rubrae, Cyithrel, Halaema, Alyndra, Lura, Braerindra, Lymsleia, Syndra, Teryani, Lyre, Chomylla, Daratrine, Eloimaya, Ilmadia, Alais, Elasha, Viessa, Eloimaya, Phelorna, Gweyr, Kethryllia, Nyna, Bellaluna, Axilya, Nushala, Anarzee, Elanil, Ahrendue, Claire, Alea, Ilmadia, Urmicca, Isilynor, Shadowmoon, Alea, Gaylia, Viansola, Shalana, Rathiain, Phyrra, Naesala, Nithenoel, Kasula, Almithara, Jeardra, Shandalar, Alais, Sariandi, Liluth, Arielimnda, Haera"
    rules = "%20$m"
}
]],
    ["elf male"] = [[
name "elf male" {

    syllablesMiddle = "Rilitar, Bellas, Hagwin, Vander, Hagwin, Ayen, Hastos, Ruvyn, Morthil, Nremyn, Quynn, Kolvar, Mythanthar, Respen, Pelleas, Rhys, Riluaneth, Vulmon, Taegen, Phaendar, Goras, Arbane, Ilimitar, Theodred, Folmon, Ailluin, Myriil, Anfalen, Bellas, Malon, Triandal, Iliphar, Ascal, Maeral, Traeliorn, Oenel, Keletheryl, Vulluin, Rhys, Nyvorlas, Khuumal, Kuornos, Pleufan, Jorildyn, Molostroi, Theodred, Tehlmar, Lyklor, Orym, Lathlaeril, Kiirion, Khidell, Alabyran, Xhalth, Folmar, Alduin, Eroan, Inialos, Rhys, Juppar, Jannalor, Felaern, Aywin, Vesstan, Ilrune, Melandrach, Thalanil, Phraan, Nopos, Theodred, Agandaur, Evindal, Dakath, Aimon, Cluhurach, Arbane, Orist, Shaundyl, Fhaornik, Josidiah, Anlyth, Vaalyun, Xalph, Connak, Olaurae, Myrddin, Ellisar, Juppar, Alosrin, Almon, Nym, Lhoris, Maiele, Khatar, Samblar, Goll, Oenel, Kendel, Aiwin, Ettrian"
    rules = "%20$m"
}
]],
    ["fetchling female"] = [[
name "fetchling female" {

    syllablesStart = "Br Dr Ec Eh Gr Ik Il J M N Or Q Qr R S Tr Uc Ug Um Us Ut Uv X Y Z H T"

    phonemesVocals = "a e i o u"

    phonemesConsonants = "c d g h j k l m n r s t v z"

    customGroupA = "o u"
    customGroupB = "a e i"

    syllablesEnd = "c h l m n r t"

    rules = "%20$s$v$c$A$50e, %80$s$v$c$B$50e, %20$s$v$c$A$e$A$50e, %80$s$v$c$A$e$B$50e"
}
]],
    ["fetchling male"] = [[
name "fetchling male" {

    syllablesStart = "Br Dr Ec Eh Gr Ik Il J M N Or Q Qr R S Tr Uc Ug Um Us Ut Uv X Y Z"

    phonemesVocals = "a e i o u"

    phonemesConsonants = "c d g h j k l m n r s t v z"

    customGroupA = "o u"
    customGroupB = "a e i"

    syllablesEnd = "c h l m n r t"

    rules = "%80$s$v$c$A$50e, %20$s$v$c$B$50e"
}
]],
    ["giant female"] = [[
name "giant female" {

    customGroupA = "Ahg Baod Beegh Bohr Bul Buli Burh Buri Chah Dhak Digri Dum Eghi Ehm Faogh Feehm Ghad Ghah Gham Ghan Ghat Ghaw Ghee Ghish Ghug Giree Gonkh Goun Goush Guh Gunri Hah Hani Haogh Hatoo Heghi Heh Hoo Houm Hree Ig Kham Khan Khaz Khee Khem Khuri Logh Lugh Maoh Meh Mogh Mouh Mugh Naoh Naroo Nham Nuh Ob Oli Orf Ough Ouh Peh Pogh Pugh Puh Quagi Rahoo Rhoo Rifoo Ronkh Rouk Saom Saori Shehi Shlo Shom Shour Shul Snaoh Suhi Suth Teb Thom Toudh Tregh Tuhli Ub Urush Ush Vuh Wah Wuh Yaum Yauth Yeeh Yih Yuh Zham"

    customGroupB = "ahg baod beegh bohr bul buli burh buri chah dhak digri dum eghi ehm faogh feehm ghad ghah gham ghan ghat ghaw ghee ghish ghug giree gonkh goun goush guh gunri hah hani haogh hatoo heghi heh hoo houm hree ig kham khan khaz khee khem khuri logh lugh maoh meh mogh mouh mugh naoh naroo nham nuh ob oli orf ough ouh peh pogh pugh puh quagi rahoo rhoo rifoo ronkh rouk saom saori shehi shlo shom shour shul snaoh suhi suth teb thom toudh tregh tuhli ub urush ush vuh wah wuh yaum yauth yeeh yih yuh zham"

    syllablesPre = "Doh, Rei, Mih, Fah, Soh, Lah, Tih, Daoh"

    syllablesPost = "doh, rei, mih, fah, soh, lah, tih, daoh"

    rules = "$P$A$20B$10B, $P-$A$20B$10B, $A$20B$10B$p, $A$20B$10B-$P"
}
]],
    ["giant male"] = [[
name "giant male" {

    customGroupA = "Ahg Baod Beegh Bohr Bul Buli Burh Buri Chah Dhak Digri Dum Eghi Ehm Faogh Feehm Ghad Ghah Gham Ghan Ghat Ghaw Ghee Ghish Ghug Giree Gonkh Goun Goush Guh Gunri Hah Hani Haogh Hatoo Heghi Heh Hoo Houm Hree Ig Kham Khan Khaz Khee Khem Khuri Logh Lugh Maoh Meh Mogh Mouh Mugh Naoh Naroo Nham Nuh Ob Oli Orf Ough Ouh Peh Pogh Pugh Puh Quagi Rahoo Rhoo Rifoo Ronkh Rouk Saom Saori Shehi Shlo Shom Shour Shul Snaoh Suhi Suth Teb Thom Toudh Tregh Tuhli Ub Urush Ush Vuh Wah Wuh Yaum Yauth Yeeh Yih Yuh Zham"

    customGroupB = "ahg baod beegh bohr bul buli burh buri chah dhak digri dum eghi ehm faogh feehm ghad ghah gham ghan ghat ghaw ghee ghish ghug giree gonkh goun goush guh gunri hah hani haogh hatoo heghi heh hoo houm hree ig kham khan khaz khee khem khuri logh lugh maoh meh mogh mouh mugh naoh naroo nham nuh ob oli orf ough ouh peh pogh pugh puh quagi rahoo rhoo rifoo ronkh rouk saom saori shehi shlo shom shour shul snaoh suhi suth teb thom toudh tregh tuhli ub urush ush vuh wah wuh yaum yauth yeeh yih yuh zham"

    rules = "$A$20B$10B, %50$A-$A$10B"
}
]],
    ["gnome female"] = [[
name "gnome female" {

    syllablesMiddle = "Bonyulo, Bixdink, Bilgus, Lissgus, Bimrgo, Thinklinkey, Bimkiulo, Lysthink, Fenyvizzle, Mittlesizzle, Fildilinkey, Lymtink, Thinbick, Thenlinkey, Glinkfinkle, Bipflonk, Bixgus, Bilbeefonk, Tyllofizzy, Mitbus, Kitlelinkey, Talkink, Binkybink, Liskink, Gynnulo, Gynndomink, Glinbynus, Tankoflonk, Tallinkey, Klokiwack, Thinbythin, Filliflink, Taldidinkle, Gynnoago, Nitly, Ketklinkle, Thinkkeesizzle, Hinkabrick, Mitthinkle, Bodibik, Syrbyfinkle, Ketris, Syrbik, Dimbick, Kelwick, Lokeefizzy, Juladink, Lololinkey, Tilkitinkle, Lymbibik, Dibink, Tannus, Elsizzle, Elbeefinkle, Mitash, Bipvizz, Lysskyago, Dosizz, Kithdiwack, Lyssfizzy, Tilkink, Liswin, Cargus, Byloflink, Fenflynk, Bipsizz, Dinkulo, Gynbithinkle, Tilthink, Juldeeulo, Katdomink, Fynkkink, Katkiflonk, Lisble, Merdiwack, Gynndeedus, Kathobrik, Lymkeergo, Katlofizzy, Lysflonk, Carvizz, Filble, Gellergo, Thenash, Binkwin, Binklitinkle, Gelulo, Tynbrik, Dindamink, Ditinkle, Billeklinkle, Nittlebik, Klofizzy, Filgus, Lymago, Mittledigo, Tindinkey, Banus, Julbink, Ditink"
    rules = "%20$m"
}
]],
    ["gnome male"] = [[
name "gnome male" {

    syllablesMiddle = "Lawizz, Filgo, Bonkbus, Nitdink, Fenlflonk, Dinksizz, Mittleklonk, Bonkbibrik, Bonkkwick, Lago, Laflink, Lodeevizz, Finflonk, Finkash, Nitdus, Binklbus, Hinlidink, Nitkeeklonk, Balibik, Hinklosizz, Hinbmink, Tovash, Mittlegus, Dinkbitank, Fillikink, Binwick, Gnokargo, Gnofinkle, Bawack, Dodibrick, Carlobrick, Bomdable, Tolosizz, Filbik, Bawick, Gelklink, Lolarn, Gnoonk, Tenkathink, Glinkdeegus, Fensizz, Bonleble, Dindink, Tenbaarn, Donkdargo, Lalatink, Dinlebrick, Burtink, Pithkeebick, Gimfizz, Tinfizz, Gelsizz, Teenkvash, Bimliarn, Todatonk, Pithosizz, Buris, Buwick, Finflonk, Gimlulo, Fenbink, Finsizz, Baolink, Binbeedink, Binkthin, Nitago, Tockawick, Donkleedink, Thinkflonk, Burkibick, Donflonk, Binkflonk, Talwick, Tocdeeflink, Babimac, Filkeewick, Buofinkle, Dimlank, Pitfinkle, Glinnus, Fenklink, Diledus, Bimleeble, Binkbrick, Finkvash, Talbeefizz, Tomink, Bonboris, Tobgus, Filgus, Thenflink, Mitash, Binaris, Tenlink, Diash, Klobnk, Bilkeefinkle, Bolink, Nitkeeflonk, Dobeeble"
    rules = "%20$m"
}
]],
    ["gnome surname"] = [[
name "gnome surname" {

    syllablesMiddle = "Twistwhistle, Tosslewizzle, Grindspan, Spannercrank, Puddlehouse, Fastspring, Puddlesprocket, Puddlenozzle, Cogstrip, Tinkcrank, Castwhistle, Mechaspan, Tinkspinner, Wobblespanner, Sadspring, Mechawhistle, Springneedle, Shortgauge, Fastwizzle, Sparksprocket, Overfuse, Finesteel, Thistleblast, Spannermaster, Puddlefuzz, Stormbonk, Mechacrank, Gearwizzle, Sparkfuzz, Sparkkettle, Draxlespindle, Mekkapipe, Springspan, Shinenozzle, Sparkwhistle, Bizzgrinder, Clickspring, Fizzleblast, Sprycrank, Sparkkettle, Stormgrinder, Castspanner, Sadspinner, Clicksprocket, Spannerbonk, Fastbonk, Mechaspinner, Mekkakettle, Puddlecrank, Thistlenozzle, Stormhouse, Springgear, Steamgear, Clickgear, Fastfuse, Casttorque, Mekkaspark, Shortspring, Twiststeel, Sparkneedle, Wobblecrank, Puddlepipe, Shinehouse, Berryspinner, Shinestrip, Twisttorque, Springcrank, Steamwrench, Cogbonk, Stormpipe, Shortpipe, Blacktorque, Tinkspark, Gearblast, Castfuse, Mechanozzle, Spannerwizzle, Castspring, Mechapipe, Puddlespinner, Grinddwadle, Tinkmaster, Fastfuse, Tosslespanner, Spannerstrip, Bizzgauge, Overfizz, Geartorque, Blackstrip, Thistlesteel, Thistlegrinder, Stormwizzle, Swifttorque, Shorthouse, Castbus, Caststrip, Shinespring, Clicksteel, Porterspring, Acerkettle, Acerpipe, Berrycrank, Shinespinner, Sadspan, Draxlepipe, Porterblast, Sprygrinder, Castfizzle, Twistcrank, Mechaspring, Wobblemaster, Bizzgauge, Finecrank, Tinkcrank, Mechasteel, Bizzspan, Shorthouse, Castdwadle, Blacktorque, Sadblast, Sadbus, Wobblegauge, Finefizzle, Wobblefizzle, Steamnozzle, Swiftwrench, Bizzspring, Finestrip, Acerfizzle, Stormtorque, Springhouse, Swiftwizzle, Steamfuzz, Shortspinner, Clickwhistle, Overspring, Twisttorque, Mechaspark, Shortwhistle, Puddlepipe, Bizzgrinder, Swiftspinner, Blackbus, Steamgauge, Blacksprocket, Overgear, Fastfizz, Coggauge, Thistlewhistle, Castspring, Swiftsprocket, Stormbus, Bizzblast, Overkettle, Sparkcrank, Twistdwadle, Sparkspanner, Swiftsprocket, Steamfuse, Berrybonk, Sparkneedle, Mechaspark, Shinepipe, Porterfuzz, Castmaster, Sadbonk, Tinkfuzz, Shortspark, Gearwhistle, Tinkwrench, Clicksteel, Berrysteel, Swiftfizz, Cogspinner, Spannerblast, Sparkfizzle, Berryspan, Fizzlepipe, Tosslewrench, Swiftdwadle, Castspinner, Swiftfuse, Overwizzle, Puddlesteel, Sprysteel, Finegauge, Swiftnozzle, Thistlepipe, Tosslebonk, Acerspindle, Bizzblast, Gearwizzle, Sparkspanner, Fizzletorque, Finehouse, Thistlebus, Shortspring, Berryspindle, Stormsteel, Tinkkettle"
    rules = "%20$m"
}
]],
    ["goblin female"] = [[
name "goblin female" {

    customGroupA = "Ach Adz Ak Ark Az Balg Bilg Blid Blig Blok Blot Bolg Boor Bot Bug Burk Chu Dokh Drik Driz Drub Duf Flug Gaw Gad Gag Gah Gak Gar Gat Gaz Ghag Ghak Ghor Git Glag Glak Glat Glig Gliz Glok Gnat Gog Grak Grat Guk Hig Irk Kak Kav Khad Krig Lag Lak Lig Likk Loz Luk Lun Mak Maz Miz Mog Mub Mur Nad Nag Naz Nig Nikk Nogg Nok Nukk Nur Pog Rag Rak Rat Rok Ronk Rot Shrig Shuk Skrag Skug Slai Slig Slog Sna Snag Snark Snat Snig Snik Snit Sog Spik Stogg Tog Unk Urf Vark Vog Yad Yagg Yak Yark Yarp Yig Yip Zat Zib Zit Ziz Zob Zord"

    customGroupB = "ach adz ak ark awg az balg bilg blid blig blok blot bolg bot bug burk bus dokh drik driz duf ffy flug g ga gad gag gah gak gar gat gaz ghag ghak git glag glak glat glig gliz glok gnat gog grak grat gub guk hig irk kak khad krig lag lak lig likk loz luk mak maz miz mub murch nad nag naz nig nikk nogg nok nukk og plus rag rak rat rkus rok shrig shuk skrag skug slai slig slog sna snag snark snat snig snik snit sog spik stogg thus tog un urf us vark yad yagg yak yark yarp yig yip zat zib zit ziz"

    syllablesPost = "ah, ay, e, ee, gah, ghy, y, ya"

    rules = "$A$p, %30$A$B$p"
}
]],
    ["goblin male"] = [[
name "goblin male" {

    customGroupA = "Ach Adz Ak Ark Az Balg Bilg Blid Blig Blok Blot Bolg Boor Bot Bug Burk Chu Dokh Drik Driz Drub Duf Flug Gaw Gad Gag Gah Gak Gar Gat Gaz Ghag Ghak Ghor Git Glag Glak Glat Glig Gliz Glok Gnat Gog Grak Grat Guk Hig Irk Kak Kav Khad Krig Lag Lak Lig Likk Loz Luk Lun Mak Maz Miz Mog Mub Mur Nad Nag Naz Nig Nikk Nogg Nok Nukk Nur Pog Rag Rak Rat Rok Ronk Rot Shrig Shuk Skrag Skug Slai Slig Slog Sna Snag Snark Snat Snig Snik Snit Sog Spik Stogg Tog Unk Urf Vark Vog Yad Yagg Yak Yark Yarp Yig Yip Zat Zib Zit Ziz Zob Zord"

    customGroupB = "ach adz ak ark awg az balg bilg blid blig blok blot bolg bot bug burk bus dokh drik driz duf ffy flug g ga gad gag gah gak gar gat gaz ghag ghak git glag glak glat glig gliz glok gnat gog grak grat gub guk hig irk kak khad krig lag lak lig likk loz luk mak maz miz mub murch nad nag naz nig nikk nogg nok nukk og plus rag rak rat rkus rok shrig shuk skrag skug slai slig slog sna snag snark snat snig snik snit sog spik stogg thus tog un urf us vark yad yagg yak yark yarp yig yip zat zib zit ziz"

    rules = "$A$90B$10B"
}
]],
    ["half-demon female"] = [[
name "half-demon female" {

    customGroupA = "Aag Karg Ulthu Alur Khark Urz Arak Krau Uti Az Kriv Uznid Azik Kuaz Virn Bral Kudu Vlaaj Braz Luri Vlag Bruh Mulk Vlash Draan Nau Vluk Drulg Nid Vluzak Guz Ninj Vraz Haug Nul Vulk Idru Nym Xau Jhaal Ranag Xid Jid Rilthu Xul Jiu Ruk Xuraj Jur Rulk Zauv Jurg Ruz Zug Jurz Saag Zuldu Kaaz Skaur Zuv"

    customGroupB = "anil bau diu dusla giu ija izil jiul lihyl lin lyrr nalu rhyl rula skiu sula ulla xhiu zihyl ziu"

    rules = "$A$B"
}
]],
    ["half-demon male"] = [[
name "half-demon male" {

    customGroupA = "Aag Karg Ulthu Alur Khark Urz Arak Krau Uti Az Kriv Uznid Azik Kuaz Virn Bral Kudu Vlaaj Braz Luri Vlag Bruh Mulk Vlash Draan Nau Vluk Drulg Nid Vluzak Guz Ninj Vraz Haug Nul Vulk Idru Nym Xau Jhaal Ranag Xid Jid Rilthu Xul Jiu Ruk Xuraj Jur Rulk Zauv Jurg Ruz Zug Jurz Saag Zuldu Kaaz Skaur Zuv"

    customGroupB = "arag bru drul inu lank lun lurr lurug nal rul ruzuk salk sul suruk ull undak uvik xulg zu zuk"

    rules = "$A$B"
}
]],
    ["halfling female"] = [[
name "halfling female" {

    syllablesMiddle = "Shelby, Savanna, Bertha, Melissa, Goiswinth, Ellinrat, Alyssa, Alpaide, Theodelinda, Leesha, Alexis, Morgan, Myrna, Myrtle, Luitgarde, Ermengard, Amanda, Tasha, Emma, Darby, Esmee, Marcatrude, Jenna, Natalie, Marigold, Genofeva, Kunegund, Camelia, Chlodosind, Elanor, Amaranth, Tabitha, Saffron, Cheryl, Rotrud, Teutberga, Gudule, Bertha, Regnetrudis, Berenga, Moschia, Tiffany, Estella, Lily, Selina, Mary, Prima, Allison, Terri, Gudula, Cora, Aregund, Diamanda, Irmgard, Vulfegundis, Caitlin, Amber, Kestrel, Mimosa, Camelia, Moira, Chrodechildis, Theoderada, Monica, Myrtle, Theoderada, Marcatrude, Begga, Theutberga, Diamond, Amy, Erica, Gomatrudis, Lanthechilde, Laura, Chrodechildis, Esmee, Menegilda, Madison, Scarlet, Kaitlyn, Natalie, Haley, Bave, Ragnachilde, Ealswid, Engelberga, Regnetrudis, Mimosa, Adelheid, Bertha, Audofleda, Theodrada, Gomatrudis, Pervinca, Rotrudis, Grace, Brunhilda, Myrna, Fatima"
    rules = "%20$m"
}
]],
    ["halfling male"] = [[
name "halfling male" {

    syllablesMiddle = "Waltgaud, Balbo, Magnus, Blanco, Theudebald, Adalhaid, Bertin, Agilbert, Basso, Hildebald, Letard, Gundovald, Samson, Meriadoc, Guntram, Humbert, Mauger, Habaccuc, Ilberic, Imnachar, Tobold, Lotho, Audoneus, Sadoc, Madoc, Willibrord, Marachar, Isengrim, Riquier, Angilbart, Carambo, Chilperic, Suidger, Hildibrand, Matfrid, Drogon, Giseler, Fastred, Faro, Lo, Fredegar, Siegfried, Togo, Bero, Andwise, Moro, Clodio, Erard, Charles, Andica, Bucca, Erard, Meginhard, Marcus, Aega, Enurchus, Gringamor, Thankmar, Sunno, Heribert, Waldolanus, Guntramn, Cassyon, Bilba, Imbert, Goisfrid, Gozolon, Tobold, Emme, Arculf, Farabert, Hildebald, Otker, Unroch, Bildad, Taurin, Dalfin, Bilbo, Nick, Imbert, Zwentibold, Corbus, Huebald, Munderic, Merimac, Majorian, Guido, Sunnegisil, Madoc, Grossman, Ragnfred, Fortinbras, Berchar, Melampus, Ted, Harding, Rathar, Arnoul, Pancras, Willibrord"
    rules = "%20$m"
}
]],
    ["halfling surname"] = [[
name "halfling surname" {

    syllablesMiddle = "Brown, Hayward, Fairbairn, Fleetfoot, Leafwalker, Farfoot, Proudbody, Greenhill, Hlothran, Longfoot, Chubb, Underfoot, Brandagamba, Gluttonbelly, Longfoot, Twofoot, Brownlock, Gawkroger, Gamgee, Bophin, Puddifoot, Wanderfoot, Undertree, Lightfoot, Tunnelly, Underlake, Zaragamba, Bolger-Baggins, Sandyman, Brandagamba, Brockhouse, Banks, Proudbody, Bilberry, Banks, Hornblower, Sandheaver, Lothran, Brockhouse, Brandagamba, Headstrong, Underfoot, Goodsong, Longfoot, Brandybuck, Puddifoot, Sackville-Baggins, Bolger, Greenhill, Heathertoes, Twofoot, Burrowes, Underlake, Brockhouse, Littlefoot, Hogpen, Brownlock, Townsend, Oldbuck, Goodchild, Brockhouse, Gluttonbelly, Rumblebelly, Knotwise, Hayward, Brandybuck, Hlothran, Proudbottom, Townsend, Silentfoot, Headstrong, Leafwalker, Diggle, Took-Brandybuck, Gammidge, Labingi, Took, Leafwalker, Brown, Dewfoot, Oldbuck, Gammidge, Gamgee, Proudmead, Twofoot, Bophin, Smallburrow, Fleetfoot, Noakes, Bunce, Bramblethorn, Riverhopper, Underlake, Proudfoot, Boulderhill, Harfoot, Longfoot, Fleetfoot, Lightfoot, Goodbody, Brandybuck, Brownlock, Goodchild, Brandybuck, Gaukrogers, Hairyfoot, Brandagamba, Maggot, Goldworthy, Hornwood, Harfoot, Baggins, Longfoot, Rumblebelly, Zaragamba, Hlothran, Took-Took, Hedgehopper, Took-Brandybuck, Bracegirdle, Cutton, Leafwalker, Goold, Heathertoes, Oakbottom, Boffin, Noakes, Wanderfoot, Galpsi, Dewfoot, Took, Sackville-Baggins, Sandheaver, Brownlock, Featherbottom, Oldbuck, Bolger-Baggins, Bilberry, Proudmead, Brown, Galbassi, Greenhill, Hayward, Bramblethorn, Fleetfoot, Fairbairn, Heathertoes, Harfoot, Goodbody, Goodchild, Leafwalker, Hornwood, Underfoot, Butcher, Elvellon, Brockhouse, Finnagund, Lothran, Hogpen, Button, Bolger-Baggins, Farfoot, Lothran, Banks, Langham, Silentfoot, Littlefoot, Labingi, Sackville, Gluttonbelly, Boffin, Bunce, Barrowes, Mugwort, Noakesburrow, Stoor, Brandagamba, Cotton, Greenhill, Diggle, Barrowes, Goodbody, Cotton, Fleetfoot, Brown, Leafwalker, Gluttonbelly, Oldbuck, Greenhill, Hornwood, Thornburrow, Hedgehopper, Hlothran, Undertree, Knotwise, Labingi, Bilberry, Baggins, Puddifoot, Longfoot"
    rules = "%20$m"
}
]],
    ["hobgoblin female"] = [[
name "hobgoblin female" {

    syllablesStart = "Af Bey Cey Dar Dir Es Fet Ha Keth Kolg Kur Malg Mev Ok Pold Rold Salt Tet Tot Turg Ut Zild Zold"
    syllablesEnd = "at d dor ek em h har hor ik im luk lat let lit m r ram rat rim rot tar uk ung ut"
    phonemesVocals = "a a a e e i"
    customGroupA = "o u"
    phonemesConsonants = "t k r m n"

    rules = "$s$e$v$20c, %10$s$e$A$40c"
}
]],
    ["hobgoblin male"] = [[
name "hobgoblin male" {

    syllablesStart = "Ak Bek Dor Dur Fet Ha Keth Kolg Kur Malg Mev Ok Pold Rold Salt Tet Tot Turg Ut Zild Zold"
    syllablesEnd = "at har hi hor la luk lut ok om ot ram rat ri rim rot tar uk ung ut"

    rules = "$s$e"
}
]],
    ["human female"] = [[
name "human female" {
    phonemesVocals = "a, e, i, o, u, y"
    syllablesStart = "Ad, Aer, Ar, Bel, Bet, Beth, Ce"N, Cyr, Eilin, El, Em, Emel, G, Gl, Glor, Is, Isl, Iv, Lay, Lis, May, Ner, Pol, Por, Sal, Sil, Vel, Vor, X, Xan, Xer, Yv, Zub"
    syllablesMiddle = "bre, da, dhe, ga, lda, le, lra, mi, ra, ri, ria, re, se, ya"
    syllablesEnd = "ba, beth, da, kira, laith, lle, ma, mina, mira, na, nn, nne, nor, ra, rin, ssra, ta, th, tha, thra, tira, tta, vea, vena, we, wen, wyn"

    // common anglo-saxon female name beginnings
    customGroupA = "Aelf, Aethel, Beald, Beorht, Cwen, Deor, Ead, Eald, God, Gunn, Hild, Leof, Mild, Os, Sae, Sige, Thur, Wig, Wine, Wulf"
    // anglo-saxon female name beginnings
    customGroupB = "Ac, Aelf, Aenes, Aethel, Aew, Ard, Arm, Baerh, Barda, Bay, Beald, Bel, Beo, Beorht, Beorn, Beran, Bitan, Blac, Blaec, Blaed, Bland, Bote, Bregu, Brun, Burg, Cadda, Caed, Cen, Ceol, Cuic, Cuth, Cwen, Cyne, Daeg, Daegel, Daegga, Deal, Deor, Dern, Dude, Dun, Ead, Eald, Ealh, Ean, Ear, Ecg, Eofor, Frea, Frith, Gar, Geat, Gisel, Glaed, God, Gold, Graeg, Grim, Gunn, Guth, Halig, Hard, Hari, Heah, Heana, Heard, Heathu, Helm, Heort, Here, Herle, Hild, Hlot, Hoga, Holen, Hrof, Hroth, Hun, Hwit, In, Isen, Kettil, Lang, Leod, Leof, Mael, Maer, Maht, Mild, Mund, North, Noth, Oe, Ondes, Ord, Orme, Os, Raegen, Rand, Read, Ric, Rim, Ruh, Run, Sa, Sae, Secg, Sele, Sig, Sige, Snel, Stan, Strang, Sunu, Swet, Swith, Theod, Thur, Tila, Tort, Treuwe, Trum, Tun, Wacer, Waer, Wald, Walt, Weald, Weard, Wict, Wig, Wil, Wine, Wulf, Wusc"

    // common anglo-saxon female name endings
    customGroupC = "beald, beorht, burg, flaed, frith, gifu, gyth, here, hild, leofu, maer, or, raed, ric, sige, thryth, waru, weald, wig, wulf"
    // anglo-saxon female name endings
    customGroupD = "aeldra, aesc, arm, beald, beorht, beorn, bert, bote, brand, burg, cromb, cyne, deal, deor, dreda, ecg, eofer, flaed, frea, frith, fugol, gar, geat, gifu, gild, glaed, god, gold, grim, gyr, gyth, haele, hard, heah, heard, helm, here, hild, hun, in, kettil, lac, leod, leofu, mael, maer, maht, mon, noth, nyd, or, raed, rand, ric, rim, run, sele, sig, sige, snel, son, stan, sterre, strang, sunu, swith, thorne, thryth, uald, wacer, wald, walh, waru, walt, weald, weard, weorth, wict, wig, wil, wini, wise, wold, wulf, wyn, wythe"

    // some pre-made names
    customGroupE = "Millosila, Arielona, Lausia, Lemana, Gruitara, Camindria, Audalaine, Craetotis, Nartia, Canoriana, Caellia, Vilendra, Hotira, Alcemma, Janollia, Vamma, Bumania, Restifre, Pladrie, Narissandra, Praxenis, Sylolga, Sevexedes, Refza, Lenne, Emefora, Jandra, Jallae, Alendia, Bumma, Valatia, Marlerta, Termana, Jastida, Lylias, Gaebia, Aemirana, Netira, Silanonia, Canovolia, Buntallea, Lavirida, Etimma, Parida, Brostira, Marlevita, Faumitia, Plaldana, Vacilia, Pelemmana, Faundra, Faustindria, Agristia, Orenoa, Dominibylla, Vonstance, Avinnia, Sibymilia, Julintea, Isolea, Restinda, Famitia, Fentuleria, Gruistae, Dominicella, Rafolfre, Pelerida, Cinstance, Sabrilene, Julitara, Isafza, Maraldana, Perlena, Antonara, Aemistia, Roserta, Sabrixedes, Lekeriana, Julene, Aemisala, Carmassia, Adriassinia, Brovresa, Sedara, Vettoria, Erila, Gera, Safira, Tundia, Arellea, Arestira, Tunitia, Constase, Gaeriana, Girara, Camitis, Fammance, Ahexedes, Vittobylla, Galenonia, Lalaillea, Vilecina, Marlentia, Pence, Pelleliana, Avrellona, Flannia, Indabel, Carlofora, Laurise, Ingugerd, Astrmund, Ariine, Haemur, Jormlaith, Lamiari, Nilssteir, Kolmgeira, Bodnhild, Beima, Frafrida, Aelasteir, Minya, Kjoone, Bodilaith, Bujorg, Hrebbi, Swanlver, Maeorg, Mavrtur, Jorine, Fredtlogi, Petred, Horsete, Matlta, Aeribbi, Susga, Evetith, Svengela, Rinlief, Aelse, Fravild, Kjoa, Sappjard, Sotrior, Eirudo, Sofiinna, Edlfnhild, Breyo, Haegreir, Aetali, Maresif, Agand, Susith, Olfilla, Thaestris, Tildeki, Alvaydis, Edlsta, Ekkjard, Tovdur, Dagmund, Fralorg, Horseigr, Sottkja, Eislfrodi, Dagnna of Stuhn, Sofigljot, Froir, Angiide, Haferd, Vibly, Eyjadil, Lieena, Grekning, Isgedis, Katlny, Lillbbi, Ulfrljot, Agnaari, Tekver, Laieror, Birestris, Rinki, Aeginna, Lynllka, Hyrthe, Vibeld, Jenin, Lydka, Anngarte, Frukmlaith, Harlevi, Nettlevi, Illdteir, Fjotdvild, Elisi, Temi, Haertur, Hafjgja, Sylguki, Eydnhild, Sorjorg, Hildwen, Rigmor, Macaird, Alejaarn, Aerki, Eislief, Abelun, Ursiestris, Gwenina, Jollief, Brinsten, Malydis, Iddrela, Aelaeke, Kirsgerd, Editror, Finnga, Njadtild, Lieete, Bujfnhild, Swanrdis, Lilfa, Ursirun, Ionaarte, Haelith, Irglver, Lailene, Barrtra, Gertta, Fralrek, Yrsabbi, Gerria, Hreorg, Ingelone, Thalgi, Holrta, Gretski, Modrine, Fraien, Belladiana, Marie, Elyzhe, Ariele, Bovkhna, Carcanelle, Chaninne, Modhille, Lysnette, Baberilie, Helveline, Relana, Lielrlette, Michyssa, Senyna, Antghre, Naneerilie, Nanaiette, Angesande, Fasehre, Dabth, Belesette, Zoette, Rhianna, Jolrine, Ronelyn, Nanassa, Caiara, Henice, Asclinie, Uailche, Helvha, Roxnique, Aurniele, Babenette, Estebeau, Malvguerite, Marayvyra, Cannadette, Matiiette, Julinetta, Cairhelle, Liseigh, Rosinetta, Rhihe, Coleda, Cananie, Frayne, Adribe, Amartte, Matianna, Rosahre, Belyn, Baberie, Yvalle, Mabrausa, Lisehine, Riaalinie, Irenanique, Daierilie, Marilde, Evanyrrya, Emuane, Miliand, Naneadette, Talaalyn, Estona, Abeloinetta, Claciene, Amalynn, Chrystyvyra, Rochudette, Ursalin, Edwina, Adithen, Fraace, Antoselle, Matienne, Dabihel, Uaieau, Deralyn, Auraitte, Guliayl, Fraene, Syneyn, Pierine, Malhe, Edrlene, Kaylah, Hana, Kyla, Bertie, Laila, Brooks, Ida, Halsey, Tiana, Justine, Carol, Helen, Anabel, Amy, Kaitlin, Chelsey, Maidy, Rosemary, Natalie, Talia, Julie, Selwin, Edlyn, Maidy, Sandra, Lindsey, Erika, Carina, Jaime, Judith, Palmyra, Luelle, Allie, Lee, Isabela, Madalynn, Nicole, Brooks, Abigale, Elyse, Johana, Hollace, Afton, Christiana, Taya, Jayla, Elisa, Ashleigh, Kimmey, Lilian, Joan-Marie, Lovie, Juliet, Barbara, Tori, Dasia, Madelynn, Kyra, Bria, Kiley, Alice, Joan-Marie, Renee, Margarita, Macie, Elizabeth, Alysa, Armani, Robina, Sybil, Aida, Brooke, Kaylee, Ashlynn, Zoie, Alden, Catarina, Selwyn, Aubrey, Yvette, Aislinn, Mariana, Madisen, Melany, Shirleigh, Hollie, Ashford, Reese, Poppy, Sydnie, Valena, Madilyn, Jenna, Raven, Kaela, Emilie, Ariel, Kaliyah, Jaelyn, Jeanette, Camyron, Julia, Adeline, Riley, Veronica, Daralis, Riley, Miracle, Kate, Nya, Aubree, Bryana, Jana, Kyla, Aurora, Fern, Fiona, Hayley, Gabriella, Melina, Alisha, Kaila, Gayle, Kirsten, Yetta, Karli, Madelynn, Reilly, Lauryn, Kasandra, Jadyn, Madisen, Lillian, Ellyn, Corliss, Chelsea, Krista, Julianne, Ashlyn, Ashlee, Delilah, Joana, Julianna, Selby, Amber, Kathryn, Ashford, Jenny, Carlie, Maeve"

    // common female cornish names
    customGroupF = "Demelza, Eseld, Jenifer, Kerensa, Lowenna, Morwenna, Rosen, Tamsyn, Tryfena, Wenna"
    // female cornish names
    customGroupG = "Ailla, Angelet, Arranz, Athwenna, Banallan, Barenwyn, Berlewen, Bersaba, Beryan, Blejan, Bryluen, Burien, Caja, Carenza, Ceinwen, Chesten, Columba, Conwenna, Cordelia, Crewenna, Cryda, Delen, Demelza, Derowen, Derwa, Dywana, Ebrel, Elestren, Elowen, Endelienta, Endelyon, Eseld, Eselt, Esyld, Eva, Ewa, Ewe, Glanna, Gweniver, Gwennol, Hedra, Jenifer, Jenifry, Jenna, Jowanet, Kayna, Kelynen, Kensa, Kerensa, Kerenza, Keresyk, Kerra, Kew, Ladoca, Loveday, Lowenek, Lowenna, Mabyn, Manacca, Mariot, Marya, Melior, Meliora, Mellear, Melloney, Mellyn, Melwyn, Melyar, Melyonen, Melyor, Meraud, Merouda, Metheven, Morenwyn, Morgelyn, Morveren, Morvoren, Morwen, Morwenna, Morwennol, Morwetha, Neraud, Nessa, Newlyn, Newlyna, Nonna, Rosen, Rozen, Rozenwyn, Senara, Sevi, Sowena, Steren, Talwyn, Tamara, Tamsyn, Tecca, Tegen, Tregereth, Tressa, Trevenna, Tryfena, Vorva, Weneppa, Wenn, Wenna, Wylmet, Ygerna, Zethar"

    rules = "$s$v$10m$10m$e, $A$C, %50$A$D, %50$B$C, %25$B$D, %20$E, 15%$F, 10%$G"
}
]],
    ["human male"] = [[
name "human male" {

    //v
    phonemesVocals = "a, e, i, o, u, y"

    //c
    phonemesConsonants = "b, c, ch, ck, cz, d, dh, f, g, gh, h, j, k, kh, l, m, n, p, ph, q, r, rh, s, sh, t, th, ts, tz, v, w, x, z, zh"

    //s
    syllablesStart = "Aer, Al, Am, An, Ar, Arm, Arth, B, Bal, Bar, Be, Bel, Ber, Bok, Bor, Bran, Breg, Bren, Brod, Cam, Chal, Cham, Ch, Cuth, Dag, Daim, Dair, Del, Dr, Dur, Duv, Ear, Elen, Er, Erel, Erem, Fal, Ful, Gal, G, Get, Gil, Gor, Grin, Gun, H, Hal, Han, Har, Hath, Hett, Hur, Iss, Khel, K, Kor, Lel, Lor, M, Mal, Man, Mard, N, Ol, Radh, Rag, Relg, Rh, Run, Sam, Tarr, T, Tor, Tul, Tur, Ul, Ulf, Unr, Ur, Urth, Yar, Z, Zan, Zer"

    //m
    syllablesMiddle = "de, do, dra, du, duna, ga, go, hara, kaltho, la, latha, le, ma, nari, ra, re, rego, ro, rodda, romi, rui, sa, to, ya, zila"
    //e
    syllablesEnd = "bar, bers, blek, chak, chik, dan, dar, das, dig, dil, din, dir, dor, dur, fang, fast, gar, gas, gen, gorn, grim, gund, had, hek, hell, hir, hor, kan, kath, khad, kor, lach, lar, ldil, ldir, leg, len, lin, mas, mnir, ndil, ndur, neg, nik, ntir, rab, rach, rain, rak, ran, rand, rath, rek, rig, rim, rin, rion, sin, sta, stir, sus, tar, thad, thel, tir, von, vor, yon, zor"

    // common anglo-saxon male name beginnings
    customGroupA = "Aelf, Aethel, Beald, Beorht, Cuth, Cyne, Deor, Ead, Eald, Gar, God, Here, Leof, Os, Sae, Sige, Thur, Wig, Wine, Wulf"
    // anglo-saxon male name beginnings
    customGroupB = "Ac, Aelf, Aenes, Aethel, Aew, Ard, Arm, Baerh, Barda, Bay, Beald, Bel, Beo, Beorht, Beorn, Beran, Bitan, Blac, Blaec, Blaed, Bland, Bote, Bregu, Brun, Burg, Cadda, Caed, Cen, Ceol, Cuic, Cuth, Cyne, Daeg, Daegel, Daegga, Deal, Deor, Dern, Dude, Dun, Ead, Eald, Ealh, Ean, Ear, Ecg, Eofor, Frea, Frith, Gar, Geat, Gisel, Glaed, God, Gold, Graeg, Grim, Guth, Halig, Hard, Hari, Heah, Heana, Heard, Heathu, Helm, Heort, Here, Herle, Hlot, Hoga, Holen, Hrof, Hroth, Hun, Hwit, In, Isen, Kettil, Lang, Leod, Leof, Mael, Maer, Maht, Mund, North, Noth, Oe, Ondes, Ord, Orme, Os, Rand, Raegen, Read, Ric, Rim, Ruh, Run, Sa, Sae, Scroc, Secg, Sel, Sig, Sige, Snel, Stan, Strang, Sunu, Swet, Swith, Theod, Thur, Tila, Tort, Treuwe, Trum, Wacer, Waer, Wald, Walt, Weald, Weard, Wict, Wig, Wil, Wine, Wulf, Wusc"

    // common anglo-saxon male name endings
    customGroupC = "beald, beorht, frith, gar, geat, hard, heard, here, maer, mund, noth, raed, ric, sige, stan, weald, weard, wig, wine, wulf"
    // anglo-saxon male name endings
    customGroupD = " aeldra, aesc, arm, beald, beorht, beorn, bert, bote, brand, cromb, cyne, deal, deor, dreda, ecg, eofer, frea, frith, fugol, gar, gard, geat, gild, glaed, god, gold, grim, gyr, haele, hard, heah, heard, helm, here, hun, in, kettil, lac, leod, leof, mael, maer, maht, mann, mon, mund, noth, nyd, raed, rand, ric, rim, run, sele, sig, sige, snel, son, stan, sterre, strang, sunu, swith, thorne, uald, wacer, waer, wald, walh, walt, weald, weard, weorth, wict, wig, wil, wine, wini, wise, wold, wulf, wyn"

    // some pre-made names
    customGroupE = "Frednath, Orahkev, Mannelf, Jackdryt, Cla-cuth, Chael"hal, Lettbeorn, Trikedra, Ceo, Berferum, Terri, Miken, Gathas, Sigvid, Meschael, Lafanne, Hewdon, Owig, Do, Richvid, Fredcar, Cenea, Mitea, Rahvia, Risbryt, Forthi, Bri-here, Joanmeri, Theod-stan, Stanlaumi, Wilsam, Ferfred, Hamcon, Gardba, Fledcen, Gardnas, Sada, Rolter, Jeffhildi, Chelwil, Gifugar, Nan, Casfast, Sanjo, Vinan, Brytjo, Burba, Wilcon, Risever, Len"char, Tonbeth, Chelsu, Shanantine, Chelaldea, Nii, Seph, Guthna, Grimber, Eal, Lichet, Viakebert, Edethelbrand, Ty"wise, Nathchardfer, Chael"ma, Rol-leofu, Beorth-leof, Garrolegel, Ja-rie, Ferd"isen, Jo-ter, A-bri, Sere"vin, Men-tom, Red-stan, Stewen, Fridhol, Esc-acar, Ga"adel, Nabetlett, Nanisendod, Ever"sam, Cwenbeobeo, Pe"ron, Ha"syl, Thonyferum, Timchar"ni, Diclas, Ricuthli, Risleelaf, Rich-ber, Holfledceol, Seph-son, Timpherfrednya, Gartonred, Syl-fred, Leofuvinwardmas, Triwarucrow, Niellensam, Deb-les, Jen"carge, Ste"tonsigdun, Crowgardtyle, Ferd"beo, Egel"bet, Crowjoanwilman, Paul-and, Pher"raniel, Sadocleofuleof, Halethelbeornliam, Ris-riephie, Brasbeornliamren, Thy-winevia, Hevellham-na, Lacjencasjack, Ridsonniman, Tynabeochar, Tim-ferumcon, Nashe-ald, Maannnaldnath, Lyfrea, Kencen, Cas-do, Brytlin, Drachard, Eddas, Tonar, Charfrea, Ratine, Lauloc, Lycome, Debtheod, Briwig, Gehelm, Rocasdan, Elila, Gormaeli, Lacman, Halchet, Lauma, Holgin, Hroinolf, Rustrinn, Brieman, Kodgan of Stuhn, Stenhar, Gukssen, Virlund, Haakdor, Rakorygg, Sjarguri, Nierenor, Andrstein, Jollvid, Joriorn, Olfrnz, Nysarr, Fareoslod, Brynrri, Manhatar, Hjovild, Assur, Skjellyn, Balfrek, Fanrd, Uchlti, Svormir, Pelflfi, Hlogorgh, Hlofwellyn, Hedtar, Istanjolf, Assuls, Swydheim, Sjorndi, Audmleid, Kolhardt, Skulrunn, Mauhies, Reiner, Vekeaf, Irreld, Brunul, Bitlir, Oslli, Alvonel, Beinmek, Frikerd, Saernwulf, Holgguri, Krakus, Raegrir, Jurgruuf, Aenaki, Angred, Snorlvar, Lonlaug, Snatneld, Vigelf, Hjote, Bronael, Deruk, Verndall, Aslfthjolf, Sibbondir, Sigdkmund, Arcldar, Aenvaul, Thalkr, Jayrkun, Avedmir, Slaruuf, Saetndi, Benoimk, Sorker, Rolgou, Galbald, Algoell, Yngntiarco, Vrailstein, Oslafmare, Thiani, Hylvild, Alruuf, Godrro, Hanses, Karllvald, Trilri, Idlatneld, Koliman, Higirolf, Karrid, Kjorstaag, Raetneld, Frodnnen, Jollknolf, Hafae, Rakonil, Lorkrn, Laraak, Eorlhelm, Onmues, Meksmar, Tovvild, Grjorom, Talmeskr, Hewngarel, Vipidall, Gurmund, Gjalten, Fjolgerd, Kunaflod, Geirom, Lassrnskar, Heddrbald, Ortinjolf, Versim, Lynoundr, Msialdr, Kyrngg, Oritberius, Crualinus, Graex, Rodwe, Glabpinian, Corentor, Dranalus, Malpttus, Durnin, Zedentor, Garrffan, Corlivupis, Linuondeius, Gavzone, Forbrio, Vlaustius, Velunin, Baszerus, Pinaortius, Breonymus, Vlanren, Sergrinus, Namtans, Matulav, Remailias, Dranllius, Irlalatinus, Murder, Albto, Barogus, Wuliulus, Luthuarius, Otiich, Somulcabor, Valuelivupis, Servogesto, Depuhonder, Telrphon, Danulicus, Steolian, Codscus, Proilvus, Plittene, Giovanni, Tapas, Galgesto, Andrcentor, Ralnnius, Alegren, Gellreas, Salvtor, Captus, Salnolian, Cartman, Cassns, Marilias, Decero, Oritideratus, Aquiuarius, Atteius, Cidtimus, Gavntin, Alberic, Varnav, Audeexus, Sulerio, Vonelus, Hirrator, Dionnhonder, Merlius, Kaslrtene, Tietimus, Ormscus, Audalius, Fraros, Bendlvus, Brotque, Nataher, Synninius, Jooreius, Amalinus, Zenoinian, Larrhius, Marseric, Viteenix, Barosanis, Cartder, Nirterio, Ralltinius, Larscius, Serwyn, Jiroventus, Naspav, Maswe, Ramtor, Caivanni, Albeorallen, Vlaerius, Cicetor, Arlumeliorus, Belcourtaine, Alagise, Berntax, Cirgnstien, Mattrtick, Marcaldald, Joulynver, Jharantoran, Uthntax, Kasasien, Eugelon, Ennachnton, Gerentente, Phinerrice, Rahntienic, Idhgonav, Robrdpar, Berananuel, Renlleert, Pauannel, Giricnach, Edgumal, Amianven, Brananrick, Sylocard, Jercders, Pauulmas, Irbnachis, Marcitusentien, Andccer, Mattcoisyd, Jhastophecetus, Albinere, Benardlan, Mauanrick, Viceulmas, Banrier, Coliretus, Jakbbard, Gryfenr, Rahasien, Nolard, Froaniselius, Gillleert, Gastnrion, Gryfionthel, Chrisedt, Mercmmubin, Relonard, Beldach, Stanberry, Hendrick, John, Wheeler, Dixon, Scotty, Trevon, Jorden, Forrest, Alton, Pearson, Neilson, Ozzie, Lukas, Varianus, Westbrook, Morven, Douglas, Keanu, Mathew, Manning, Ransley, Hamilton, Triston, Dallin, Darrin, Erick, Harv, Bert, Calvert, Patton, Ryton, Marsden, Oswin, Sanborn, Jaden, Darrin, Bergess, Normie, Bordan, Glenn, Karl, Jagger, Hyatt, Clifton, True, Caden, Albert, Wheeler, Nelson, Reginald, Elton, Thormond, Jarrod, Ben, Daryll, Bronson, Kenton, Allan, Jake, Studs, Solomon, Rohan, Quintin, Gabriel, Connor, Whit, Pierce, Marshall, Colby, Wake, Dwenn, Martus, Jack, Shane, Casey, Toby, Jorden, Brentan, Steve, Harvey, Mark, Bryant, Caden, Studs, Spence, Lukas, Rabbit, Jaiden, Beldon, Stanbury, Adrian, Winfield, Bo, Conrad, Keenan, Pierson, Will, Ted, Nolan, Neil, Chuck, Renault, Carson, Wesley, Dillan, Rell, Winfred, Roderick, Brocton, Howard, Kipp, Stuart, Ramsey, Sawyer, Andrew, Daryl, Darrel, Terrel, Barksdale, Dwyghte, Marsdon, Wallas, Turner, Braxton, Whitby, Westcott, Webb, Charlie, Newmie, Daniel, Lindon, Edmund, Shane, Gael, Millard, Braydon, Casey, Corey, Waverly, Stockwell, Tristin, Johnny, Manley, Brodie, Eduardo, Robinson, Burne, Axel, Remmie"

    // common male cornish names
    customGroupF = "Daveth, Digory, Gerens, Jacca, Jory, Margh, Myghal, Perran, Tristan, Wella"
    // male cornish names
    customGroupG = "Alan, Alun, Arthur, Arthyen, Austell, Benesek, Blyth, Branek, Branwalather, Brengy, Breoc, Bryok, Budic, Buthek, Cadan, Cador, Cadreth, Caradoc, Carasek, Carrow, Caswyn, Cleder, Clemow, Clesek, Colan, Colyn, Corentyn, Cornelly, Costentyn, Costetyn, Crantok, Credan, Daveth, Davy, Denzel, Digory, Docco, Doniert, Donyerth, Durngarth, Elid, Enoder, Ervan, Feoc, Gawen, Gerens, Gerent, Germoc, Germoe, Glewas, Goran, Gorlas, Goron, Gorthelyk, Gourgy, Gwinear, Gwynek, Herygh, Hicca, Howel, Hydroc, Iahan, Ives, Jacca, Jago, Jamma, Jory, Jowan, Kaveran, Kenal, Kenan, Kenver, Kenwyn, Keresyk, Kevern, Kitto, Ludwan, Maban, Madern, Malgen, Manuel, Margh, Marrek, Massen, Mawgan, Maylwen, Mellyan, Melor, Melyn, Meriasek, Merryn, Milyan, Myghal, Nadelek, Nechtan, Nerth, Neythen, Nicca, Padern, Pasco, Pawly, Peder, Pencast, Peran, Perran, Petroc, Petrok, Piran, Rewan, Ruan, Rumon, Ryel, Samson, Seleven, Selyf, Sennen, Silyen, Sithny, Sythyn, Talan, Talek, Tomas, Trevedic, Tristan, Trystan, Udy, Uther, Uthno, Vark, Vyvyan, Welet, Wella, Weryn, Wethinoc, Withell, Worrec, Yestin, Ythel"

    rules = "$s$10v$10c$10m$e, $A$C, %50$A$D, %50$B$C, %25$B$D, %20$E, 15%$F, 10%$G"
}
]],
    ["human surname"] = [[
name "human surname" {

    syllablesEnd = "Fenarikversen, Asardesen, Fenrarkessen, Walker, Jurgarnessen, Saransson, Alehrsson, Gjaldersen, Harariksen, Mjarikeson, Ingrarmesen, Engmaenson, Ehrensveson, White, Hararmesson, Gjarmessen, Torvenrsen, Crow, Hahrersen, Bjaldeson, Sorahrikssen, Singer, White, Saransen, Alrardessen, Kjaldssen, Hahrenssson, Fenraensen, Bjariksen, Kjanssen, Ingrenssson, Mjorisverson, Ahlanssen, Soraroksen, Jargisssen, Kjahrson, Ulfransson, Jurganerson, Northerner, Haggard, Torvahrssen, Harisson, Asgornsen, Lorentanus, Giorette, Posienus, Hodgalian, Hasanius, Dorain, Armieim, Ramabo, Oload, Velvtlilia, Sorand, Petim, Bruienus, Bradronicus, Wavlocius, Hofidenius, Conmoton, Ohoengius, Riliadia, Krenix, Logsia, Coluseius, Pelaus, Douatrius, Oloacia, Trebol, Cadilocius, Vicirus, Vasillin, Arioria, Plalia, Aerilida, Jeraler, Cerrianus, Curitiulonus, Iuland, Sibalis, Hereonicus, Caeredius, Plalades, Krextarian, Plalar, Gabciatius, Orannnus, Valneim, Curiranox, Facilalian, Sorllius, Fraellia, Curtlilius, Arcand, Ostosinia, Fraharia, Vliarus, Vunipter, Monnian, Vinkwell, Wavrtinius, Purttian, Nuncdes, Jannder, Anzant, Angioria, Melinnius, Catsillius, Wavrustiris, Furollius, Micousus, Iniavius, Acciagan, Lioilius, Petrllida, Sirumevus, Famlidus, Hodgimus, Glorullus, Loldia, Decintanus, Lovvia, Faulocius, Tasinnius, Dralon, Flacanian, Aretdacia, Catrrel, Runeissaeia, Scerrus, Scinia, Poniorman, Scotance, Ratodicus, Floey, Sepunceia, Hertnoslin, Catelian, Voniennius, Cartuleius, Cedndia, Junenus, Jannaso, Stoiierre, Jurnnie, Lencgine, Maral, Philla, Bincert, Endetieri, Hastcel, Jentene, Viraey, Ganetecou, Macive, Rolsmax, Ganory, Raraire, Jeaford, Tyneques, Jond, Erglle, Freyamont, Madaenard, Aumitte, Biennis, Herrach, Limquardt, Marieron, Settuchamp, Bellert, Valaire, Phinette, Laboic, Binion, Amevanne, Lothle, Artquardt, Jemhaire, Gaerlion, Philie, Blakoric, Moorrush, Trafield, Andhart, Malerry, Maneamont, Hawklamont, Birfield, Dufnette, Petinette, Panovieve, Valtvanne, Johnson, Norton, Outerbridge, Foy, Stanton, Langley, Carlton, Clive, Addington, Home, Thorp, Thackeray, Tattersall, Crowder, Beverly, Clapham, Langley, Swet, Camden, Haley, Morley, Blakemore, Barney, Morton, Hamet, Swailes, Whitley, Hamilton, Bentham, Lincoln, Clayden, Bourne, Brady, Branson, Nutlee, Stanford, Spaulding, Swale, Beckwith, Swett, Pinkerton, Shelly, Remington, Chatham, Huxley, Chester, Morton, Berkeley, Denholm, Royston, Stanford, Nunnally, Dryden, Brownrigg, Smythe, Kimberly, Stamper, Dayton, Foy, Hornsby, Reeves, Hildom, Notley, Asheton, Colton, Haley, Adlam, Merton, Smythe, Byron, Shurman, Brandon, Preston, Clayton, Smithy, Swales, Duke, Nutlea, Fisc, Ramsey, Thornton, Graeme, Stanton, Beverly, Hartford, Blakemore, Dalton, Dalton, Dudley, Hayden, Bradford, England, Acton, Clare, Graeme, Stampes, Sutton, Berkeley, Graham, Allerton, Stanley, Blackwood, Middleton, Law, Cheek, Morton, Brown, Stamper, Brent, Bunce, Coombs, Alby, Digby, Swale, Nunnally, Reed, Barclay, Sagar, Currington, Carlyle, England, Ashley, Oakley, Sweet, Knottley, Foy, Stevenson, Bradly, Emsworth, Clifton, Sharman, England, Branson, Reeve, Bentham, England, Penney, Breeden, Dryden, Steven, Deighton, Hackney, Garfield, Nibley, Nutlea, Trollope, Kendall, Padley, Hayes, Landon, Viciuseius, Meroustius, Velvonia, Valonix, Curid, Aeridwine, Aerima, Amiurus, Salentius, Artre, Conidwine, Kreustiris, Sialissaeia, Sexbenus, Gonedenius, Decitian, Tragdenius, Sceranis, Sesder, Donnorman, Atruius, Fauio, Matynoslin, Plenceia, Scotllida, Iuluneim, Aciltrius, Cipsiso, Paleer, Bolapin, Artoidia, Pevver, Varanius, Aurrpus, Cingoner, Agruuliulus, Cenoanian, Artena, Quintius, Cerulus, Mantanus, Peleadia, Arteectus, Pelitian, Auruino, Loraich, Fulcbatius, Vidussiner, Melirecus, Blondacia, Rulimevus, Curiccus, Sibunia, Vunnssius, Midal, Roseagia, Benissaeia, Hanouceius, Melinagus, Riendicci, Cnililia, Purllida, Doraarus, Claeccus, Muslilius, Amalidus, Plingrius, Jurubenus, Carrellius, Broildor, Sesttilius, Harsarel, Axivelus, Nereciatius, Harmario, Horaiusus, Iuluium, Philne, Turrrellius, Civgoner, Polti, Allronicus, Evitedius, Broagrius, Aerlalian, Quauseius, Hervius, Laenlilia, Hoflienus, Decige, Vonver, Lexarian, Bolandia, Cinnonius, Signanis, Titullin, Cariesius, Calreia, Plaelius, Curicinnius, Fraugrius, Orienix, Graely, Herreius, Virina, Tullsiner, Posstiris, Cinnrium, Burildor, Mussnnia,  Hahrervonsdottir, Mjahriksdottir, Tarbarikesdottir, Bjaeldsdottir, Jorgenrdottir, Torbariksdottir, Argarikesdottir, Tarbifkdottir, Ulriksdottir, Windrime, Ravencrone, Mjendottir, Sorarnsdottir, Ehrenrsdottir, Bulwark, Bjoerdottir, Hahrorndottir, Jurgarsdottir, Alfahriksdottir, Harorkesdottir, Mojisversdottir, Bjoaldersdottir, Mjanderdottir, Harornedottir, Herarmedottir, Sararndottir, Mojensvesdottir, Bulwark, Ingmaldedottir, Bjoornsdottir, Sarifkdottir, White, Kjarsdottir, Ingrifkdottir, Sarehrsdottir, Wulfharth, Sorardesdottir, Tarbifksdottir, Mojehrsdottir, Kjarnesdottir, Bjissdottir, Bjisorsdottir, Alranerdottir, Enrarikedottir, Ingrenrsdottir, Razegette, Jondalaine, Jelsaud, Aulnick, Mannognese, Guliene, Jencal, Tusrry, Phirienele, Lauues, Chree, Ancooriane, Manaud, Yscrnis, Adroal, Franrush, Locippe, Chrlaine, Settbatha, Onius, Marahans, Jentorard, Laudrelle, Acquieri, Beastiana, Valteance, Hawkuelle, Braues, Belevan, Acqufort, Mallntene, Auras, Lencreinace, Fraslle, Erelulanie, Dolbanne, Motiuelle, Maunand, Dielcel, Stoialaine, Leteton, Laroinie, Bontick, Rolaence, Frainie, Eardel, Rarolaude, Lortavan, Woodique, Brolee, Stegrelle, Rarilie, Eartrine, Yvierre, Surikeley, Moreley, Rolre, Jemmarc, Mothwode, Encerrienele, Selolanie, Aurarde, Alouault, Guerien, Enderk, Ernas, Merivan, Ervrel, Eardinius, Lylcette, Mortal, Ildenius, Adrreinace, Velrush, Galmaulese, Panofield, Endrchad, Melion, Peneion, Panoufort, Biedwulf, Sidravan, Ninlerd, Jesomax, Rararc, Vettuette, Yvierles, Frerorard, Natic, Magiont, Mildenhall, Stevenson, Rutland, Newbery, Helton, Shelby, Godwin, Nutlee, Berkeley, Riley, Byron, Smithies, Morley, Ridley, Williams, Stevens, Hartford, Abram, Sherman, Clifton, Mendenhall, Clive, Shurman, Hackney, Thornton, Ashley, Godwin, Hammett, Sampson, Ashton, Ainsworth, Swet, Stanton, Swett, Presley, Thornton, Fiske, Smith, Keats, Melling, Shirley, Eastoft, Earle, Clayden, Shelby, Adlam, Torp, Sweat, Chester, Peddle, Newbury, Shurman, Thorpe, Dalton, Eastaughffe, Cooper, Harding, Kimberly, Gartside, Swales, Roscoe, Goodwin, Hamilton, Bradford, Stevens, Garside, Nash, Pinkerton, Eastoft, Oldham, Gartside, Townend, Hayhurst, Wither, Yeardley, Stonebridge, Royston, Colby, Rutland, Wyther, Keats, Penny, Lea, Spalding, Burton, Stansfield, Fisc, Nottley, Notleigh, Cotton, Sidney, Clapham, Reid, Bentham, Langley, Knottley, Dryden, Digby, Dudley, Swale, Presley, Cooper, Goodwin, Hale, Fletcher, Nutlee, Soames, Peddle, Helton, Breeden, Hartford, Smythe, Swales, Browning, Eastaughffe, Ashton, Stanton, Tattersall, Barclay, Clayden, Lindsey, Crowder, Chatham, Wheatley, Atherton, Asheton, Kelsey, Burbridge, Wheatley, Duke, Benson, Law, Acton, Holt, Noonan, Sydney, Mildenhall, Morton, Spaulding, Langley, Harrison, Paddle, Darby, Alby, Ogden, Merton, Chatham, Crowder, Graeme, Addington, Ironkettle, Merkiller, Nightingale"

    syllablesPre = "the_"
    syllablesMiddle = "Greycloak, Trollsbane, Northerner, Maulhand, Outlaw, Stonearm, Wanderer, Gifted, Lean, Innocent, Frenzied, Halfhand, Haggard, Wild, Broken, Wise, Knife, Unbroken, Tongue, Calm, Ebonhand, Lean, Elfkiller, Unlucky, Flayer, Peacock, Rotted, Candle, Blind, Outcast, Unseen, Contemptible, Despicable, Rockbreaker, Large, Windrime, Warlock, Sweltering, Old, Young, Tiny, Bloodmouth, Trollsbane, Cook, Beard, Bright, Crook, Long, Short, Small, Strong, Swift, Blythe, Free, Fry, Good, Keen, Moody, Pratt, Sharp, Smart, Snell, Raven, Ironic, Abbott, Angel, Baron, Bishop, Darling, Earle, King, Lord, Loveman, Child, Cousin, Goodman, Guest, Master, Newman, Palmer, Pilgrim, Peagrim, Pegram, Bald, Bold, Faithful, Hard, Savage, Stout, Rider, Hare, "

    // some pre-made names
    syllablesPost = "Ballard, Blackman, Black, Brown, Crisp, Green, Gray, Grey, Hoar, Pollard, Read, White, Whitehead, Armstrong, Turnbull, Stark, Bird, Cock, Crane, Crowe, Dove, Finch, Hawk, Jay, Partridge, Peacock, Pye, Raven, Rook, Sparrow, Swan, Woodcock, Wren, Brock, Buck, Bull, Bullock, Drake, Fitch, Fitchett, Fox, Hare, Hart, Hogg, Lamb, Todd, Wolf, Flint, Frost, Gold, Lilly, May, Snow, Steele, Summer, Winter, Free-Jumper, Wet-Child, Brittle-Nail, Boulder-Cloak, Soul-Anvil, Poor-Smasher, Once-Crusher, Hearth-Loom, Banner-Toes, Free-Light, War-Child, Corundum-Sung, Cloud-Strider, Blue-Guard, Summer-Skinner, Double-Legs, Anvil-Winter, Knot-Tamer, Wolf-Defender, Thrice-Torment, Night-Rival, Blue-Defender, Snow-Crusher, Double-Finger, Maiden-Hammers, Oath-Mouth, Honey-Loom, Soul-Anvil, Troll-Toes, Snow-Shoal, Doom-Foot, Brittle-Maiden, Dragon-Plank, Troll-Thief, Flat-Eye, Corundum-Giver, Iron-Thief, Brandy-Shield, Secret-Drums, Seven-Shaper, Oath-Tamer, Ghost-Shaper, Fine-Sage, Shade-Hull, Wine-Sot, Poor-Maiden, Red-Head, Broken-Shaper, Pure-Smith, Anvil-Nose, Boulder-Fur, Flame-Giver, Once-Tamer, Early-Sung, Swift-Spring, Fair-Raed, Early-Maiden, Seven-Fire, Far-Shifter, Honey-Colossus, Hammer-Tooth, Golden-Swords, Short-Bear, Banner-Honored, Triple-Leg, Cairn-Crusher,  Fair-Trotter, Storm-Fist, Head-Smasher, Hearth-Hand, Drunken-Arm, Long-Brand, Wolf-Gale, Green-Tamer, Worm-Scourge, Cairn-Scourge, War-Pommel, Fine-Dawn, Nail-Drinker, War-Outlaw, Rock-Hewer, Death-Eater, Nightingale, Shadow-Raed, Honey-Loom, Nail-Mouth, Little-Trotter, Dark-Bearer, Fine-Sailer, Star-Skinner, Dead-Helm, Wolf-Winter, War-Knee, God-Torn, Secret-Giver, Slayer, Bellow-Nail, Night-Eyes, Anvil-Brand, Frozen-Plank, Black, Blackett, Blackhead, Blacklock, Blake, Brown, Dark, Dunn, Dunnett, Darkhead, Blount, Blundell, Blunden, Blunt, Bright, Fair, Fairfax, Fairhead,  Gold, Sherlock, Shining_Locks,  Read, Reed, Reid, Rouse, Rowse, Rudd, Russell, Gray, Grey, Hoar, Silver, Ballard, Pollard, Cripps, Crisp, Curl, Curley, Curling, Lovelock, Beard, Baird, Grant, Laing, Lang, Long, Longbone, Longfellow, Longman, Longshanks, Bass, Bassett, Little, Littler, Peppercorn, Pettit, Petty, Short, Shorter, Bigg, Bradman, Broad, Broadribb, Metcalfe, Mutch, Puddifat, Pudding, Thick, Baines, Bones, Smale, Small, Smallbones, Thynne, Crookbain, Crook, Crooks, Cruikshanks, Crump, Sheepshanks. General. Broadhead, Greathead, Head. Foot. Hand, Whitehand,  Blackie, Brodie, Brownie, Godney, Goosey, Hawkey, Hawkeye, Littley, Smalley, Lilley, Lilly, White, Rose, Black, Blackman, Brown, Carbonell, Cole,  Coleman, Collier, Moor, Morris, Pretty, Sweet, Beale, Bell, Blanchflower, Blossom, Fair, Flower, Flowerdew, Honeydew, Lilley, Love, Rose, Sweet, Sweetdew, Sweetlove"

    // common cornish family-names
    customGroupA = "Berriman, Care, Curnow, Noall, Pearce, Penrose, Quick, Rowe, Trevorrow, Vial"
    // cornish family-names
    customGroupB = " Andrewartha, Angrave, Annear, Anning, Bain, Baragwanath, Beckerleg, Bedell, Bennetto, Bennetts, Berriman, Berryman, Bescoby, Bice, Biddick, Binney, Blamey, Boase, Boden, Bolitho, Bonython, Borlase, Bosanko, Bosanquet, Bray, Briddon, Bryant, Carbines, Cardell, Care, Carlyon, Carnell, Carveth, Causley, Chegwidden, Chenhalls, Chenoweth, Clemow, Clemson, Climo, Clymo, Coad, Cocking, Colenso, Colley, Congdon, Corin, Couch, Cowling, Craddick, Crago, Craze, Crowle, Cundy, Curnow, Daniel, Deveril, Dobell, Dowling, Eade, Edwards, Ellis, Endean, Eva, Faull, Frayne, Freeman, Freethy, Galtey, Geach, Geake, Godden, Gole, Goss, Gribbin, Gynn, Hain, Haines, Hambly, Hannaford, Hannah, Harris, Hayne, Hendra, Hobby, Hocking, Hodge, Hollow, Hosking, Hoskins, Inch, Isbell, Ivey, James, Jasper, Jelbart, Jennings, Jewell, Johns, Joliffe, Jolly, Keast, Keen, Keigwin, Kempthorne, Kersey, Kestle, Kinver, Kittow, Lander, Landreth, Lanyon, Lawry, Lean, Leggo, Liddicoat, Lowry, Maddaford, Maddern, Magor, Martin, Mayne, Menadue, Mitchell, Moon, Morcom, Murrish, Nancarrow, Nankervis, Nankivel, Newth, Nicholls, Ninnis, Noall, Noon, Oates, Odgers, Old, Olver, Opie, Otes, Palk, Pascoe, Pawley, Paynter, Pearce, Pellew, Penberthy, Pender, Pengelly, Penhaligon, Penhallow, Penn, Penrose, Pentreath, Penwarden, Perkin, Perrin, Peters, Pethick, Phillips, Poldark, Polmear, Praed, Prowse, Quick, Quintrell, Raddall, Restorick, Retallack, Richards, Rodda, Rogers, Rose, Roseveare, Rosewall, Rosewarne, Roskelly, Roskilly, Rouncefield, Rowe, Rowse, Rule, Rundle, Ryall, Sanders, Scobel, Skewes, Smith, Snell, Spargo, Stevens, Tamblyn, Tangye, Tanner, Teague, Terrill, Thomas, Tinney, Tonkin, Trebilcock, Tredinnick, Trefusis, Tregear, Tregellas, Tregelles, Tregenza, Tregloan, Treglown, Tregoning, Tregonning, Trelawney, Treleavin, Treloar, Tremain, Tremayne, Trembath, Tremelling, Trenance, Trerice, Treseder, Tresillian, Trestrail, Trethew, Trethewey, Trethowan, Trevain, Trevaskis, Trevellick, Trevelyan, Treverton, Trevethan, Trevithick, Trevorrow, Trewarthen, Treweeke, Trewhella, Trewin, Trezona, Trounson, Trudgen, Truscott, Tyack, Uren, Veal, Vear, Vellenoweth, Venton, Verran, Vial, Vosper, Voss, Warne, Warren, Wearne, White, Wickett, Williams, Windle, Withiel, Yelland, Yourand"

    rules = "%50$p, $e, %10$10P"$m"_$p, %10$10P$m, %20$10P"$m"_$e, %20$10P$m, %10$A, %10$B"
}
]],
    ["ifrit female"] = [[
name "ifrit female" {

    syllablesStart = "A Ci E Em Fa Fe Fi Fu Ful Ga Ge Gu Ha Hi Hur I Ir La Le Lu Ma Ni Qi Sa Si Su U Uq Wil Wu Ze Zu"
    syllablesEnd = "ah dre dri dru du em en he hi hu in is la ly lyu lu ma me mi n nu qa qeh qhi qri ra ran rhan rhe rhu ri rlu rlun ry rya ta the thi this tin ty tya tyi tyu twa twi ya ye yi wirh wu"

    rules = "$s$e$20e$5e"
}
]],
    ["ifrit male"] = [[
name "ifrit male" {
    syllablesStart = "A Ba Be Bu Da De E Ga Ge Gi Ja Je Ji Ke Ki Ma Ma Me Mi Mu Ne Ra Ri Ru Ta Te Ti U Va Ve Vi Vu Za"
    syllablesEnd = "ci cij cil cun cut fe fej fim fit gam gel gut ja jad jig jul kaj ke kel ket kin ku kug kuh kuj kum kun kut la le let luh lul lum mag me miq na naj nat ne neh nim nu qa qej qig qil ra rah rat re reh rej rig ru rul rut va vaj van vaq vel vig vin viq vit vu vug"

    rules = "$s$e"
}
]],
    ["infernal"] = [[
name "infernal" {

    customGroupA = "Alu Alz Avu Azaz Baph Baz Cha Fraz Garl Garu Gla Hra Mal Nahu Nal Nasu Paz Raz Tha Thalu Bre Dre Gel Gle Gre Hez Rez Rezu Tze Gzi Hriz Hzi Idrau Itha Ixu Lilu Riz Yil Dromu Gro Lol Moz Olth Oxu Sco Tho Bu Bul Buz Chru Dru Ghu Gura Guz Hruz Huz Kul Lurhz Muz Ru Shu Ssu Szul Thu Ulchru Utu Vul Zu Zul Baal Ghaa Kraa Phaal Raal Saa Bial Oazo Soaz Ruaz Gya Yaa Bael Nee Ziel Yee Aiaz Shai Reoz Duoi Drau Ghau Glau Mau Sau Tzau Iuz Juu Rhuu Vuul Zuu"

    customGroupB = "alu alz avu azaz baph baz cha fraz garl garu gla hra mal nahu nal nasu paz raz tha thalu bre dre gel gle gre hez rez rezu tze gzi hriz hzi idrau itha ixu lilu riz yil dromu gro lol moz olth oxu sco tho bu bul buz chru dru ghu gura guz hruz huz kul lurhz muz ru shu ssu szul thu ulchru utu vul zu zul baal ghaa kraa phaal raal saa bial oazo soaz ruaz gya yaa bael nee ziel yee aiaz shai reoz duoi drau ghau glau mau sau tzau iuz juu rhuu vuul zuu"

    phonemesVocals = "u u u o o i i a a e"
    phonemesConsonants = "z y v r l j"

    rules = "$A$v$c$B, $A$c$v$B, %25$A-$v$c$B, %25$A-$c$v$B"
}
]],
    ["kobold female"] = [[
name "kobold female" {

    syllablesStart = "A Aa Ad As Az De E Es Fi Ga Gal Gar Gur Har I Id Li Lul Ma Mis Mo Mod Ne No Nos O Par Po Ra Ri Rol Sa Sad Siz Sok Tar Tol U Va Vas Vis Vo Za Zi"

    syllablesEnd = "a ag ak as az du e eh ga gar gees gra gru gu hoo il in ka kas ke ko koo kri kro kru krun ku kuk la le lem li lis non or os ra ral re rek ri ro ros se si sis so soo sra sro sru sus tro zok zra zu "

    rules = "$s$e$15e$10e$5e"

}
]],
    ["kobold male"] = [[
name "kobold male" {

    syllablesStart = "Ak Crox Cru Dhez Dhel Dhi Dra Dri Drox Drun Ea Gak Ge Get Gha Ghe Gred I Il Ip Ja Je Jo Kib Kog Mak Mol Olp Or Qe Qor Qra Qrar Qrel Qril Ril Ror Rus Yra Vad Ve Vhop Vip Vot Za Zal Zee Zo Zor"

    syllablesEnd = "ah al alp an ap ar ark da dhik doo erk gag ghe hark holk hud ib ik ir kex kolk kre la ld lob ma mak me merk nal nalp nesk ni nosk nri nuld od og ra rad ras re roo rud trad xas xeb zad zax ze zen zep zi zin zo zor"

    rules = "$s$e$15e$10e$5e"

}
]],
    ["ogre female"] = [[
name "ogre female" {

    customGroupA = "Argh Barsh Bog Burz Dof Drok Drub Drug Dub Dug Dul Dursh Dush Duz Faug Fug Ghakh Ghar Ghash Ghol Ghor Ghukk Ghul Glub Glud Glug Gluz Gom Grad Grash Grob Grogg Grok Grol Gru Gruf Gruk Grul Grum Grumf Grut Gruz Guhl Gulv Hai Hrung Hur Hurg Kai Klob Krod Kug Kulk Kur Lorg Lug Lukh Lum Lurz Lush Luz Makh Maug Molg Mud Mug Mul Murk Muzd Nakh Narg Obb Rolb Rukh Ruz Sharg Shruf Shud Shug Shur Shuz Slub Slud Slug Snad Snog Thrag Thulk Thurk Trug Ulg Ur Urd Urgh Urkh Uz Yug Yur Zud Zug"

    customGroupB = "argh barsh bog burz dof drok drub drug dub dug dul dursh dush duz faug fug ghakh ghar ghash ghol ghor ghukk ghul glub glud glug gluz gom grad grash grob grogg grok grol gru gruf gruk grul grum grumf grut gruz guhl gulv hai hrung hur hurg kai klob krod kug kulk kur lorg lug lukh lum lurz lush luz makh maug molg mud mug mul murk muzd nakh narg obb rolb rukh ruz sharg shruf shud shug shur shuz slub slud slug snad snog thrag thulk thurk trug ulg ur urd urgh urkh uz yug yur zud zug"

    syllablesPost = "ah, ay, gah, ghy, y, ya"

    rules = "$A$B$10B$p"
}
]],
    ["ogre male"] = [[
name "ogre male" {

    customGroupA = "Argh Barsh Bog Burz Dof Drok Drub Drug Dub Dug Dul Dursh Dush Duz Faug Fug Ghakh Ghar Ghash Ghol Ghor Ghukk Ghul Glub Glud Glug Gluz Gom Grad Grash Grob Grogg Grok Grol Gru Gruf Gruk Grul Grum Grumf Grut Gruz Guhl Gulv Hai Hrung Hur Hurg Kai Klob Krod Kug Kulk Kur Lorg Lug Lukh Lum Lurz Lush Luz Makh Maug Molg Mud Mug Mul Murk Muzd Nakh Narg Obb Rolb Rukh Ruz Sharg Shruf Shud Shug Shur Shuz Slub Slud Slug Snad Snog Thrag Thulk Thurk Trug Ulg Ur Urd Urgh Urkh Uz Yug Yur Zud Zug"

    customGroupB = "argh barsh bog burz dof drok drub drug dub dug dul dursh dush duz faug fug ghakh ghar ghash ghol ghor ghukk ghul glub glud glug gluz gom grad grash grob grogg grok grol gru gruf gruk grul grum grumf grut gruz guhl gulv hai hrung hur hurg kai klob krod kug kulk kur lorg lug lukh lum lurz lush luz makh maug molg mud mug mul murk muzd nakh narg obb rolb rukh ruz sharg shruf shud shug shur shuz slub slud slug snad snog thrag thulk thurk trug ulg ur urd urgh urkh uz yug yur zud zug"

    rules = "$A$B$10B"
}
]],
    ["orc female"] = [[
name "orc female" {

    syllablesMiddle = "Sharamph, Oghash, Durz, Bula, Grat, Ragash, Lash, Ushat, Burzob, Bumph, Sharn, Urzoth, Glob, Bugdurash, Gulfim, Shelur, Dulug, Burzob, Bula, Borba, Sharamph, Shazgob, Mogak, Ghorza, Ghorza, Umog, Urzoth, Yazgash, Bolar, Ushat, Nargol, Lagakh, Morn, Urzoth, Lambug, Grat, Yotul, Ulumpha, Bashuk, Ghob, Rogbut, Kharzug, Murzush, Bashuk, Kharzug, Rolfish, Gul, Gul, Sharog, Murob, Grat, Garakh, Bogdub, Shagdub, Shel, Borba, Bugdurash, Borba, Shagdub, Urzoth, Gluronk, Bogdub, Durz, Bolar, Yotul, Bor, Gashnakh, Gonk, Sharog, Gul, Shazgob, Ghak, Lambug, Rogmesh, Bagrak, Mogak, Ghak, Rogbut, Ugak, Ugak, Grat, Dulug, Shadbak, Gluronk, Gul, Umog, Burzob, Bum, Grat, Gluronk, Bor, Rolfish, Mogak, Ugor, Urog, Burub, Mogak, Umog, Shelur, Mazoga, Ugaurash, Batutha, Volrog, Globh, Oraftharz, Gloz, Ragpha, Gashbul, Orbugol, Mazramph, Uglaim, Bulfol, Gonk, Basht, Murbnakh, Rulurz, Gasbut, Muraz, Gonzush, Bulba, Lazrak, Gham, Voltur, Orbuh, Oragha, Sharak, Morngar, Homl, Bolob, Duratharz, Bugdtha, Murmalah, Rulfgdub, Morza, Ugozush, Sloesh, Rulnakh, Glurza, Ghaktha, Morntharz, Bagrzush, Shelmalah, Lamut, Lagagakh, Ghoboth, Ulorz, Burug, Shardurz, Mogabog, Burzraz, Bora, Boladurz, Uroggdub, Homlur, Murbraz, Ulumt, Glubut, Lashdurz, Rolfzug, Bashsha, Yazdbak, Gulfug, Mazoish, Burfim, Glaszob, Mogob, Grazth, Slout, Mornzob, Bashat, Dululur, Mornga, Kharash, Mazsha, Bogdakh, Murzum, Durgrz, Bathuk, Ulotlur, Ugakkh, Mogzug, Bashramph, Umogog, Shal, Ragarol, Gonrn, Ulumt, Glurarz, Grazob, Shadzug, Urogoga, Mazrzug, Batonk, Dulkh, Gratzush, Bogdk, Aroub, Mogdzug, Lagrzug, Uroga"
    rules = "%20$m"
}
]],
    ["orc male"] = [[
name "orc male" {

    syllablesMiddle = "Spathu, Podagog, Hebub, Ginug, Sabub, Peghed, Mabub, Yerug, Owkbanok, Xonoth, Urgan, Ghazat, Oogugbu, Narhbub, Bilge, Igmut, Apaugh, Durz, Uram, Welub, Xonoth, Zarod, Woghuglat, Yalakgh, Slaugh, Dergu, Bazur, Larek, Olmthu, Slapdud, Zarfu, Zlughig, Kharag, Buomaugh, Wanug, Frug, Mahk, Jregh, Peghed, Zahgigoth, Rugdumph, Opilge, Clog, Quugug, Kilug, Grat, Crothu, Xoruk, Grogmar, Xug, Supgugh, Oggugat, Mugarod, Xoruk, Vabugbu, Slapdud, Xothkug, Vorgarag, Hibub, Sorgulg, Alog, Dalthu, Ekganit, Onog, Nag, Adgulg, Mug, Kerghug, Vruhag, Urul, Bogrum, Gunaakt, Vugub, Hugmug, Nurbag, Xuag, Opilge, Grung, Owkbanok, Rogdu, Gnadug, Zugorim, Nag, Aguk, Bogakh, Fogugh, Pretkag, Urim, Yolmar, Gunag, Alog, Oagungad, Yadba, Olaugh, Abghat, Nakgu, Zilge, Yadba, Zorgulg, Zurpigig, Yargzum, Dubagorn, Malz, Boruok, Barokub, Orokbul, Rogar, Oglum, Lorzush, Olpamorz, Broburz, Mauhin, Umugok, Kofflakh, Murzrag, Bugrragdush, Olurgash, Shumra, Malkg, Ushbumol, Shelnk, Molor, Khadhulakh, Grogumph, Ghamrlorz, Lumsh, Olpel, Bashrz, Mogrha, Yador, Largob, Olug, Kurush, Snagmash, Muzorz, Baroulakh, Bazgulakh, Lurodum, Mazomonk, Ulmuong, Mugdfutto, Bogakh, Uzgash, Yargag, Graus, Balarash, Yatborz, Brugumol, Grufish, Ulmat, Glusmbu, Azukb, Bugbumol, Broamph, Oglha, Botnarz, Gruzul, Nagrmborz, Maszum, Ogruhulakh, Olfibob, Bogrin, Rogbagorn, Muluin, Snakzum, Mahlak, Mulunok, Khaguk, Mashkul, Lumdk, Gurazum, Urzoulub, Yargron, Brokrkub, Bragulakh, Guabagorn, Ulagak, Ogluamul, Sharmonk, Borzum, Yatan, Yasog, Urar, Magagdush, Shobrkul, Nagrutto, Gruish, Shaklakh, Yatg, Urulkil, Umuzub, Shumborz, Gluh, Durbrag, Khahel, Yamorz, Largug, Shamrkub, Gratgnak, Ushnac, Azukborz, Grusur, Rugrbash, Gulaub, Orokmba, Lurbamog, Duraug, Ushnurz, Lurush, Rugdshnag, Ughagnak, Orokat, Urzlak, Ghamulakh, Shelel, Grogsh, Murgob, Othmus, Yatunamub, Kurdburz, Uzgba, Brugbagorn, Mahkdul, Mahkmba, Krog, Guarfish, Urburum, Mulfutto, Ulaghumph, Masthmuk, Gadbar, Bogrzub, Ushnong, Ulagzonk, Khaong, Buruub, Lugdkil, Maguumbu, Murmash, Ughagog, Kofnamub, Bazulub, Mashgob, Ghunmar, Buranar, Shelhakh, Muzgrbash, Shegog, Ulmumonk, Lurdumph"
    rules = "%20$m"
}
]],
    ["orc surname"] = [[
name "orc surname" {

    syllablesMiddle = "Bogugol, Lumbgdum, Khazhug, Orkgramph, Dugk, Boglgurz, Ulargk, Bugmakh, Gulfbak, Shadra, Yarzfish, Buzrat, Uftbag, Mukug, Magagum, Lagdra, Shubrgakh, Gargham, Mashma, Orbuduk, Burgk, Uzgh, Basilslag, Magagramph, Mogan, Duguh, Trakub, Ogarfish, Maroar, Largbek, Trairbag, Uzughol, Dulamgog, Gamoam, Uzganar, Rimharz, Baguub, Gramim, Bagrgul, Muzurn, Barorba, Khagat, Glogob, Bumla, Kashhel, Lurkk, Lumdborgob, Khazob, Dugl, Ufthdum, Shuluk, Ogduborgob, Gloum, Bogrnag, Logrog, Barogham, Bogrug, Aglharzol, Burgul, Gramgamph, Rugga, Gururzuf, Brokdum, Olorzgub, Morghamph, Bagrol, Traamph, Aglhel, Dumulg, Bagrsh, Khaimph, Bonob, Bugpok, Mughrump, Gamshnar, Burbrkub, Khatmakh, Ugdor, Malobug, Magaash, Gururgakh, Olurob, Uzgku, Masrag, Mogdmbak, Ugduku, Bumrolg, Brou, Ulab, Nayba, Bashar, Lumoim, Gorum, Rusmbak, Borgham, Khasz, Barad, Shulz, Grutur, Ghodu, Buggdub, Baturba, Logozor, Khatak, Gulfgakh, Agagdulg, Kasmakh, Shubbog, Dullump, Hubor, Orkumba, Logkh, Glurkh, Gurash, Gluhnag, Yagbu, Muzgh, Boghush, Badak, Ogdmakh, Khara, Bolbak, Bogath, Urgaharz, Ushuamakh, Orkuurn, Batrak, Luzph, Uzulob, Yarzu, Morggurz, Dughol, Broog, Khazbul, Bargzuf, Sharzol, Gurudu, Morgarz, Magrlob, Glurgarz, Lumbl, Burbrag, Rugdrish, Khargak, Boggrak, Gasrak, Agugur, Garzag, Uzgrat, Bagdgdulg, Bagdlor, Durgzol, Naybar, Barlob, Khagth, Mogdgramph, Naydborgob, Buriak, Laglob, Burorz, Bural, Atumlg, Gonth, Mulur, Snagkub, Atumsharzol, Kasek, Gholarn, Magrg, Buraum, Luzgbek, Atugdu, Logook, Broan, Buglul, Azolor, Nolorg, Glukub, Atulor, Dushgub, Hubrim, Draarn, Bumpshnar, Basrn, Muzgob, Burbba, Atuwog, Bargash, Yarkh, Maraku, Bogugk, Luzgub, Gharfish, Muzgdbuk, Kharat, Baghakh, Baraek, Dushnar, Lumbash, Logrgul, Yargrga, Rimprz, Gurwog, Marh, Shulharzol, Grazor, Burbborgob, Boglhnikh, Gashur, Gamoug, Yarurga, Lazrzog, Azorrish, Morbak, Kasmgog, Uzgurol, Ulfiduk, Draharzol, Buglth, Ugrump, Agadrzuf, Yaglob, Yarzak, Murunar, Guldar, Uzgfim, Khazhnar, Gortilslag, Rugoarn, Rushgamph, Murur, Ugdmgog, Moghku, Trazuf, Gashbak, Shaza, Loghgarn, Bumptur, Ufthk, Bolmrolg, Burbrzog, Malgdum, Skangur, Maroilslag, Basgakh, Khalob, Shubnag, Gluul, Bogrbak, Shulat"
    rules = "%20$m"
}
]],
    ["oread female"] = [[
name "oread female" {

    syllablesStart = "A Bes Bhe Bhi Bhir Bis Bu Da Deh E Gha Ghal Ghi Ghof Ha He Hem Hil Hin Hus I La Le Mol Nan Ni No Nu Nus Ny O Pa Pas Pim Po Poh Ra Re Rhe Rhes Rhom Ri Roh Ros Sa Ser Shal Sir Sum Thas Ti Tol Tom Tu U Un Va Vah Vi Vos Vu "
    syllablesEnd = "an ce cesh cha cho cih cu de dha dhe dhi e ef el fa fhes fhi fhu fi ha he hi hir huh hum hyi la lar le lha li lit ma mi mo mu na ne nen nhe nhi ni nish no nus ny nyu ra raf ri rin ru ry rye ryo sa se sha she shi shor shu si sy te tha the thin tho ti ty tye tyu vi vo ya yin"

    rules = "$s$e$40e$10e"
}
]],
    ["oread male"] = [[
name "oread male" {

    syllablesStart = "Ah An Ar Bo Bon Dan De Gan Gar Gun I Ir Ja Jey Jon Jun Lal Lol Lor Lun Mal Men Mon Na Nan Nud Nul Ny O Ol On Por Pyl Ro Run Ry Sar Se Si Sol Son Suh Sul To Ty Ur Vom Vy Yl"
    syllablesEnd = "an da dam dan dar dat dil dol dom dom don dos du dum dum dum dur dus fam fo ha hat het hom hun hut lah len lod lom lu lun lur lus mal mem mim mom mon mon mor mu mum mum mum mus mym nan nat nom nut rer ret rin rmu rud run ta tam tan tar thon thot thu thun tor tys va vet vhar vhat vir voh vot vror vros vu vum vum vum vy"

    rules = "$s$e$50e"
}
]],
    ["ratfolk female"] = [[
name "ratfolk female" {

    syllablesStart = "Ag Am B Br Cr Dj Dr En Ev G Gl Gn H  J Icr Ik It K Kn Kr Kv N P Pr R Sc Sk Spl Sr St T Tin Tr V Vr Z Zr"
    phonemesVocals = "e ee el i in"
    customGroupA = "a eh en o"
    phonemesConsonants = "c d g h k l m n q r s t v z"
    syllablesPost = "al cit creeg crig den deen det din dit e eq el heek hc hk hz ik im iq kit kiz tch kwee kwik kzit meeq meq miq muq mvim neek nig nihn nik skee skiv skree skreek skrit skriv sneek snik tchee ven veen vic vin weesk wreek zez zis"

     rules = "$s$v$c, %25$s$v$c$v$c, %10$s$A$c, %3$s$A$c$v$c, %30$s$v$p, %3$s$A$p"
}
]],
    ["ratfolk male"] = [[
name "ratfolk male" {

    syllablesStart = "Ag Am B Br Cr Dj Dr En Ev G Gl Gn H  J Icr Ik It K Kn Kr Kv N P Pr R Sc Sk Spl Sr St T Tin Tr V Vr Z Zr"
    phonemesVocals = "e ee i in"
    customGroupA = "a an eh en o"
    phonemesConsonants = "c d g h k l m n q r s t v z"
    syllablesPost = "cit crag creeg crig dahl den deen det din dit eq heek hc hk hz ik im iq kan kit kiz tch kwee kwik kzit meeq meq miq moq muq mvim neek nig nihn nik nzat skee skiv skree skreek skrit skriv sneek snik tchee ven veen vic vin weesk wreek zez zis"

     rules = "$s$v$c, %25$s$v$c$v$c, %15$s$A$c, %5$s$A$c$v$c, %30$s$v$p, %7$s$A$p"
}
]],
    ["sprite female"] = [[
name "sprite female" {

    customGroupA = "Dex Gliss Tink Flax Goss Tiss Flim Hex Trill Fliss Liss Trist Flix Min Twill Foss Misk Twiss Frisk Raff Twisp Friss Ress Twix Gess Riff Weft Glan Rill Wesk Glax Saff Winn Glim Shim Wisp"

    customGroupB = "afer amer anel arel asti efer enti erel ifer imer inel irel"

    rules = "$A$B"
}
]],
    ["sprite male"] = [[
name "sprite male" {

    customGroupA = "Dex Gliss Tink Flax Goss Tiss Flim Hex Trill Fliss Liss Trist Flix Min Twill Foss Misk Twiss Frisk Raff Twisp Friss Ress Twix Gess Riff Weft Glan Rill Wesk Glax Saff Winn Glim Shim Wisp"

    customGroupB = "aldo allo amo ando aroll aron asto endo eroll eron esto ondo"

    rules = "$A$B"
}
]],
    ["sylph female"] = [[
name "sylph female" {

    syllablesStart = "A Ca Ce Ci Cu Da Ey Fa Fe Fi Fu Ga Ge Ha He Hel Hi Hu Huz I Ja Je La Li Lu Ma Mi Mu Ni Sa Se Si Su U Va Vu Wa Wu Zu"
    syllablesEnd = "ad al am an ash az dal dan ded den dul dun ed fal fam fil fin gam gel gin gum id if il im in is ish iv jid kad kel kid kim kud lin mul mun nal nem nu nun sad sed sen sh sum ud ul um un va vam ved ven vun wen win zad zed"
    customGroupA = "fi gi ka ju la ma mi mu sa si vi vu wi"
    phonemesVocals = "a a e i i u"

    rules = "$s$e$50e$80v, %50$s$e$A"
}
]],
    ["sylph male"] = [[
name "sylph male" {

    syllablesStart = "A Ca Ce Ci Cu Da Ey Fa Fe Fi Fu Ga Ge Ha He Hel Hi Hu Huz I Ja Je La Li Lu Ma Mi Mu Ni Sa Se Si Su U Va Vu Wa Wu Zu"
    syllablesEnd = "ad al am an ash az dal dan ded den dul dun ed fal fam fi fil fin gam gel gi gin gum id if il im in is ish iv jid ju ka kad kel kid kim kud la lin ma mi mu mul mun nal nem nu nun sa sad sed sen sh si sum ud ul um un va vam ved ven vi vu vun wen wi win zad zed"

    rules = "$s$e$50e"
}
]],
    ["tengu female"] = [[
name "tengu female" {

    //Male Names: .
    //Ebon Black
    //feather claw
    //High Broad
    //beak roost

    syllablesStart = "Bek Bel Buk Caw Chak Chuk Chuz Gaak Kar Kra Kraa Kraak Kaak Kra Krap Kre Oun Pez Pin Pra Pree Pri Pu Qack Qre Qro Qru Rok Tai Tchi Xai Xeep"

    customGroupA = "Ah Ba E Ju O Pi Po Qu Ra Ru Ta Xe"

    syllablesEnd = "ah caw cha ch chor chu ck croa gaak gh igh ir je ka kar kee koa kra kraa kraak kaak la lee meck mu nan ne nir pee pu qek qoon qul quz re rek rel ta taa tee toa tiu ugh un vaak ye yeck yi yoi zack ze zo zul"

    rules = "$s$80e$25e, %10$s-$s, %10$A$e$15e, %4$A-$s$30e"
}
]],
    ["tengu male"] = [[
name "tengu male" {

    //Surnames ???
    //Ebon Black
    //feather claw
    //High Broad
    //beak roost

    syllablesStart = "Aah Baa Bek Beek Beel Bel Biuk Buk Caw Chak Chiuk Chuk Chiuz Chuz Een Gaa Gaak Joo Jiu Kaar Kar Kra Kraa Kraak Kaak Kra Krap Kre Oun Ooah Pez Pee Pin Pra Pree Pri Piu Poo Pu Qack Qra Qraa Qre Qree Qriu Rok Tai Tchi Xai Xeep"

    customGroupA = "Ah Ba Ju O Pi Po Qu Ra Ru Ta Xe"

    syllablesEnd = "ah caw cha ch chor chu ck croa gaa gaak gh igh ir je ka kar kee koa kra kraa kraah kraak kaak la lee meck mu nan ne nir pee pu qek qoon qul quz re rek rel ta taa tee toa tiu ugh un vaak ye yeck yi yoi zack ze zee zo zul"

    rules = "$s$80e$25e, %20$s-$s"
}
]],
    ["books"] = [[
name "books" {
   syllablesStart = "compact heavy huge large small thick thin tiny "
   syllablesMiddle = "ancient bejewelled brass-bound brittle charred cracked decorated delicate dirty dusty embossed embroidered enormous gilted hide-covered iron-bound iron-wrought laced leather leather-bound light mangled old ornate papyrus parchment ragged rune-covered satin-covered scrawl-covered shadowy shimmering silk-covered slender sooty tattered used worn"
   syllablesEnd = "black blue brown golden gray green orange purple red silvery white yellow "

   rules = "$40s_$40m_$e"
}
]],
    ["inns"] = [[
name "inns" {
    syllablesStart = "Sleeping Prancing Jumping Hopping Rolling Running Dashing Leaping Winking Grinning Smiling Swinging Falling Shouting Winding Babbling Crying Weeping Sinking Rising Climbing Whining Laughing Hunting Roaming Roving Prowling Singing Dancing Glancing Staring Cheating Lying Sitting Prying Flying "
	
    syllablesMiddle = "Red Orange Yellow Green Blue Indigo Violet Black White Grey Velvet Maroon Tan Brown Silver Golden Bronze Granite Gleaming Shining Dull Gilded Beaming Blazing Burning Bright Dim Dark Tall Short Fat Skinny Small Large Grand Lowly Gangly Thin Wide Drunken Sober Wet Dry High Low Royal Favoured Smart Foolish Tiring Full Empty New Old Brandished Polished Sparkling Matted Broken Mended Fallen Risen Lifted Emerald Pink Cerulean Lavish Glazed Flattened Tipped Sheltered Stray Lone Lonely Vile King"s Queen"s Prince"s Princess" Lucky Cunning Sultry One-Eyed Lazy Fair Bountiful Jolly Blind Hidden Frozen "
	
    syllablesEnd = "Clam Snail Snake Fox Aardvark Cat Bobcat Lion Tiger Panther Tigress Lioness Tomcat Wolf Mouse Horse Stallion Pony Mare Foal Colt Cub Man Woman Mermaid Shark Seahorse Otter Rabbit Deer Doe Buck Stag Skunk Polecat Lynx Squirrel Chipmunk Kite Eagle Falcon Hawk Kingfisher Crown Helmet Cup Cask Bowl Sceptre Staff Peasant Moon Sun Princess Prince King Queen Chalice Tankard Mug Vixen Leopard Zebra Moose Bird Monkey Donkey Pine Maiden Lady Ox Cougar Ass Dog Badger Bat Phoenix Alerion Firebird Thunderbird Wentiko Monster Goblin Giant Rat Hole Bottle Sword Shield Chest "
	
    rules = "The_$s_$e, The_$m_$e"
}
]],
    ["potions"] = [[
name "potions" {
   syllablesStart = "bubbly translucent flickering heavy misty oily opaque sandy smelly sparkling thick thin viscous swirly blubbery clotted"
   syllablesMiddle = "dark light"
   syllablesEnd = "blue brown cyan golden green magenta orange pink purple red yellow turquoise violet mercury gray white black silvery"
   customGroupA = "blood_red amber bright clear milky muddy murky rainbow-hued rusty shimmering shiny slimy speckled watery icky mottled glowing blazing dull"

   rules = "%60$s_$m_$e, %20$s_$e, %30$A"
}
]],
    ["towns"] = [[
name "towns" {
  syllablesPre = "East, Fort, Great, High, Lower, Middle, Mount, New, North, Old, Royal, Saint, South, Upper, West"
  syllablesStart = "Ael, Ales, Apple, Ash, Bald, Barrow, Bay, Bed, Bel, Bell, Birdling, Black, Blue, Bow, Bran, Brass, Bright, Brown, Bruns, Bulls, Camp, Cherry, Clark, Clarks, Clay, Clear, Cold, Copper, Corn, Cross, Crystal, Dark, Deep, Deer, Drac, Eagle, Earth, Edge, Elk, Elles, Elm, Ester, Ewes, Fair, Falcon, Fall, Ferry, Fire, Fleet, Fox, Glass, Gold, Grand, Green, Grey, Guild, Hammer, Hart, Hawks, Hay, Haze, Hazel, Hemlock, Ice, Iron, Kent, Kings, Knox, Layne, Lint, Lor, Mable, Maple, Marble, Mare, Marsh, Mill, Mist, Moon, Mor, Mud, Nor, Oak, Orms, Ox, Oxen, Pear, Pine, Pitts, Port, Purple, Ray, Red, Rich, Roch, Rock, Rose, Ross, Rye, Salis, Salt, Shadow, Silver, Skeg, Smith, Snow, Sows, Spell, Spring, Spruce, Staff, Star, Steel, Still, Stock, Stone, Strong, Summer, Swan, Swine, Sword, Swyn, Val, Wart, Water, Well, Wester, Wheat, White, Wild, Winter, Wolf, Wool, Wor, Yellow"
  syllablesEnd = "ash, bank, barrow, borne, borough, bridge, brook, burg, burgh, burn, bury, castle, cester, cliff, coast, crest, croft, dale, dam, dell, dor, dorf, edge, fall, field, ford, fort, gate, grad, hall, ham, haven, hill, hold, hollow, holm, hurst, iron, keep, kirk, lake, land, ley, lyn, marsh, mere, mill, minster, mist, mont, moor, mount, mouth, ness, pond, pool, river, shade, shire, shore, side, stead, stoke, ston, summer, thorpe, ton, town, vale, ville, way, wich, wick, wood, worth"
  syllablesPost = "Annex, Barrens, Barrow, Corner, Cove, Crossing, Dales, Dell, Estates, Forest, Furnace, Grove, Haven, Heath, Hill, Junction, Landing, Meadow, Park, Plain, Point, Reserve, Retreat, Ridge, Springs, View, Village, Wells, Woods"
  rules = "$15P_$s$e_$15p, $s$e"
}
]],
}

-- ======================
--  LAZY DISCOVERY & LOADING
-- ======================

local function discover_sets()
    if set_sources ~= nil then
        return set_sources
    end
    set_sources = {}
    for set_name, _ in pairs(embedded_cfgs) do
        set_sources[set_name] = { kind = "embedded", value = set_name }
    end
    if space and space.listPages then
        local pages = space.listPages()
        for _, page in ipairs(pages) do
            local p = page.name
            if string.sub(p, 1, #DATA_PREFIX) == DATA_PREFIX then
                local set_name = basename(p)
                set_sources[set_name] = { kind = "page", value = p }
            end
        end
    end
    return set_sources
end

local function parse_page(page_path)
    local text = space.readPage(page_path)
    if not text then
        error(string.format("Page \"%s\" not found!", page_path))
    end
    return parse_text(extract_cfg_text(text))
end

local function ensure_loaded(name)
    if namegen_generators_list[name] ~= nil then
        return namegen_generators_list[name]
    end
    local sources = discover_sets()
    local src = sources[name]
    if src == nil then
        error(string.format("The name set \"%s\" has not been found.", name))
    end
    if src.kind == "embedded" then
        parse_text(embedded_cfgs[src.value])
    else
        parse_page(src.value)
    end
    return namegen_generators_list[name]
end

local function clear_cache()
    namegen_generators_list = {}
    set_sources = nil
    if editor and editor.flashNotification then
        editor.flashNotification("NameGen cache cleared")
    end
end

-- ======================
--  WORD VALIDATION
-- ======================

local function word_has_triples(str)
    str = str:lower()
    for i = 1, #str - 2 do
        local a = str:sub(i, i)
        local b = str:sub(i + 1, i + 1)
        local c = str:sub(i + 2, i + 2)
        if a == b and a == c then
            return true
        end
    end
    return false
end

local function word_has_illegal(data, str)
    str = str:lower()
    if not data.illegal then
        return false
    end
    for i = 1, #data.illegal do
        if str:find(data.illegal[i]) then
            return true
        end
    end
    return false
end

local function word_repeated_syllables(str)
    local word = str:lower():gsub("['%-_]", "")
    for step = 2, math.min(5, math.floor(#word / 2)) do
        for i = 1, #word - step + 1 do
            local search = word:sub(i, i + step - 1)
            local sub = word:sub(i + step, (i + step) + step - 1)
            if search == sub then
                return true
            end
        end
    end
    return false
end

local function word_is_ok(data, str)
    return (#str > 0)
        and not word_has_triples(str)
        and not word_has_illegal(data, str)
        and not word_repeated_syllables(str)
end

local function word_prune_spaces(str)
    str = str:gsub(" +$", "")
    str = str:gsub("^ +", "")
    str = str:gsub(" +", " ")
    return str
end

-- ======================
--  GENERATION
-- ======================

local function get_lst_from_token(token, data)
    if token == "P" then
        return data["pre"]
    elseif token == "s" then
        return data["start"]
    elseif token == "m" then
        return data["middle"]
    elseif token == "e" then
        return data["end"]
    elseif token == "p" then
        return data["post"]
    elseif token == "v" then
        return data["vocals"]
    elseif token == "c" then
        return data["consonants"]
    elseif token == "?" then
        return (math.random(1, 2) == 1) and data.vocals or data.consonants
    elseif token >= "A" and token < "P" then
        return data["cg" .. token:lower()]
    elseif token == "'" then
        return { "'" }
    end
end

local function generate_custom(name, rule)
    local random = math.random
    local data = ensure_loaded(name)
    if data == nil then
        error(string.format("The name \"%s\" has not been found.", name))
    end

    local buf, i, it
    local attempts = 0
    repeat
        attempts = attempts + 1
        if attempts > MAX_ATTEMPTS then
            error(string.format(
                "Could not generate a valid name for \"%s\" (rule \"%s\") after %d attempts.",
                name, rule, MAX_ATTEMPTS
            ))
        end
        buf = ""
        i = 1
        while i <= #rule do
            it = rule:sub(i, i)
            if (it >= "a" and it <= "z")
                or (it >= "A" and it <= "Z")
                or it == "'"
                or it == "-"
            then
                buf = buf .. it
            elseif it == "/" then
                i = i + 1
                buf = buf .. rule:sub(i, i)
            elseif it == "_" then
                buf = buf .. " "
            elseif it == "$" then
                local chance = 100
                i = i + 1
                local tok = rule:sub(i, i)
                if tok >= "0" and tok <= "9" then
                    chance = 0
                    while tok >= "0" and tok <= "9" do
                        chance = chance * 10 + tonumber(tok)
                        i = i + 1
                        tok = rule:sub(i, i)
                    end
                end
                if chance >= random(100) then
                    local lst = get_lst_from_token(tok, data)
                    if lst == nil then
                        error(string.format([[Wrong rules syntax (it:"%s", rule:"%s")]], tok, rule))
                    end
                    if #lst == 0 then
                        error(string.format(
                            "No data found in requested group (wildcard %s). Check rule %s.",
                            tok, rule
                        ))
                    else
                        buf = buf .. (lst[random(1, #lst)]:gsub("_", " "))
                    end
                end
            end
            i = i + 1
        end
    until word_is_ok(data, buf)

    return word_prune_spaces(buf)
end

local function generate(name)
    local data = ensure_loaded(name)
    if data == nil then
        error(string.format("The name \"%s\" has not been found.", name))
    end
    if not data.rules or data.rules:size() == 0 then
        error(string.format("The rules list for \"%s\" is empty!", name))
    end
    return generate_custom(name, data.rules:choice())
end

local function possible_rules(str)
    local res = { [str] = true }
    while true do
        local changed = false
        for rule, _ in pairs(res) do
            local chance_rule = rule:match("%$?[%a_'%- ]*(%$%d+[%a_'%- ]+)%$*.*$")
            if chance_rule then
                local a = rule:gsub(chance_rule, "")
                local b = rule:gsub("%$%d+", "$", 1)
                res[rule] = nil
                res[a] = true
                res[b] = true
                changed = true
                break
            end
        end
        if not changed then
            break
        end
    end
    return res
end

local function exhaust_rules(name)
    local data = ensure_loaded(name)
    if not data or not data.rules then
        error(string.format("No rules found for \"%s\".", name))
    end
    local rules = {}
    for v in data.rules:values() do
        rules[#rules + 1] = v
    end
    local plain_rules = {}
    for _, rule in ipairs(rules) do
        local possible = possible_rules(rule)
        for plain, _ in pairs(possible) do
            plain_rules[#plain_rules + 1] = plain
        end
    end
    return plain_rules
end

local function map_all(fcn, tab, idx, ...)
    if idx < 1 then
        fcn(...)
    else
        local t = tab[idx]
        for i = 1, #t do
            map_all(fcn, tab, idx - 1, t[i], ...)
        end
    end
end

local function exhaust_set(name)
    local names = {}
    local data = ensure_loaded(name)
    local rules = exhaust_rules(name)
    local function combine(...)
        local t = { ... }
        local str
        for _, v in ipairs(t) do
            if v ~= nil and v ~= "" then
                str = (str and (str .. v) or v)
            end
        end
        if str then
            str = word_prune_spaces(str)
            names[str] = str
        end
    end
    for _, rule in ipairs(rules) do
        local groups = {}
        local tokens = split(rule:gsub("%$", " "))
        for _, token in ipairs(tokens) do
            for c in string.gmatch(token, ".") do
                local lst = get_lst_from_token(c, data) or { [1] = c:gsub("_", " ") }
                if lst == nil then
                    error("invalid list: " .. tostring(c))
                end
                groups[#groups + 1] = lst
            end
        end
        map_all(combine, groups, #groups)
    end
    return names
end

local function get_sets()
    local pages = discover_sets()
    local t = {}
    for k, _ in pairs(pages) do
        t[#t + 1] = k
    end
    table.sort(t)
    return t
end

-- ======================
--  PUBLIC API
-- ======================

namegen.get_sets = get_sets
namegen.parse_page = parse_page
namegen.generate = generate
namegen.generate_custom = generate_custom
namegen.exhaust_set = exhaust_set
namegen.exhaust_rules = exhaust_rules
namegen.clear_cache = clear_cache

-- ======================
--  COMMANDS
-- ======================

local function pick_and_generate()
    local sets = get_sets()
    if #sets == 0 then
        editor.flashNotification("No NameGen data pages found under " .. DATA_PREFIX)
        return
    end
    local options = {}
    for _, set_name in ipairs(sets) do
        options[#options + 1] = { name = set_name }
    end
    local selected = editor.filterBox("NameGen", options, "Select a name generator set")
    if selected and selected.name then
        local generated = generate(selected.name)
        editor.insertAtCursor(generated)
    end
end

command.define {
    name = "NameGen: Generate Name",
    run = pick_and_generate
}

command.define {
    name = "NameGen: Clear Cache",
    run = clear_cache
}

slashCommand.define {
    name = "namegen",
    displayName = "NameGen: Generate Name",
    description = "Pick a NameGen data set and insert a generated name",
    aliases = { "ng" },
    group = "Insert",
    run = pick_and_generate
}
```
