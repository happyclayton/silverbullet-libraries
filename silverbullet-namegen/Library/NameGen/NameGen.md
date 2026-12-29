---
name: Library/happyclayton/silverbullet-namegen/NameGen.md
tags: meta/library
requires: ../Data/books.md
requires: ../Data/inns.md
requires: ../Data/potions.md
requires: ../Data/towns.md
requires: ../Data/Creatures/aasimar female.md
requires: ../Data/Creatures/aasimar male.md
requires: ../Data/Creatures/catfolk female.md
requires: ../Data/Creatures/catfolk male.md
requires: ../Data/Creatures/dragon female.md
requires: ../Data/Creatures/dragon male.md
requires: ../Data/Creatures/drow female.md
requires: ../Data/Creatures/drow male.md
requires: ../Data/Creatures/dwarf female.md
requires: ../Data/Creatures/dwarf male.md
requires: ../Data/Creatures/dwarf surname.md
requires: ../Data/Creatures/elf female.md
requires: ../Data/Creatures/elf male.md
requires: ../Data/Creatures/fetchling female.md
requires: ../Data/Creatures/fetchling male.md
requires: ../Data/Creatures/giant female.md
requires: ../Data/Creatures/giant male.md
requires: ../Data/Creatures/gnome female.md
requires: ../Data/Creatures/gnome male.md
requires: ../Data/Creatures/gnome surname.md
requires: ../Data/Creatures/goblin female.md
requires: ../Data/Creatures/goblin male.md
requires: ../Data/Creatures/half-demon female.md
requires: ../Data/Creatures/half-demon male.md
requires: ../Data/Creatures/halfling female.md
requires: ../Data/Creatures/halfling male.md
requires: ../Data/Creatures/halfling surname.md
requires: ../Data/Creatures/hobgoblin female.md
requires: ../Data/Creatures/hobgoblin male.md
requires: ../Data/Creatures/human female.md
requires: ../Data/Creatures/human male.md
requires: ../Data/Creatures/human surname.md
requires: ../Data/Creatures/ifrit female.md
requires: ../Data/Creatures/ifrit male.md
requires: ../Data/Creatures/infernal.md
requires: ../Data/Creatures/kobold female.md
requires: ../Data/Creatures/kobold male.md
requires: ../Data/Creatures/ogre female.md
requires: ../Data/Creatures/ogre male.md
requires: ../Data/Creatures/orc female.md
requires: ../Data/Creatures/orc male.md
requires: ../Data/Creatures/orc surname.md
requires: ../Data/Creatures/oread female.md
requires: ../Data/Creatures/oread male.md
requires: ../Data/Creatures/ratfolk female.md
requires: ../Data/Creatures/ratfolk male.md
requires: ../Data/Creatures/sprite female.md
requires: ../Data/Creatures/sprite male.md
requires: ../Data/Creatures/sylph female.md
requires: ../Data/Creatures/sylph male.md
requires: ../Data/Creatures/tengu female.md
requires: ../Data/Creatures/tengu male.md
---
A fantasy name generator which inserts a randomly generated name of a selected ancestry and gender (e.g. dwarf female, elf male). Ideal for GMs using Silverbullet to make notes at the table, or during prep.

This is a Silverbullet Space Lua port of [LukeMS/lua-namegen](https://github.com/LukeMS/lua-namegen) with lazy-loaded data pages under `Library/NameGen/Data/`.

Each generator set lives in its own Markdown page containing the original `.cfg` syntax inside a ```` ```namegen ```` fenced code block (plain `.cfg` text without a fence is also accepted). Data pages are **not** read or parsed at startup—each set is loaded and cached only when first requested.

## Usage

* **Command Palette:** `NameGen: Generate Name` (or `NameGen: Clear Cache` after editing a data page)
* **Slash command:** `/namegen` (alias: `/ng`)
* **Lua API:**
  * `namegen.get_sets()` — returns a sorted list of available set names
  * `namegen.generate(name)` — generates a name from the named set (lazy-loads on first call)
  * `namegen.generate_custom(name, rule)` — generates a name using a custom rule string
  * `namegen.exhaust_set(name)` — returns all possible names for a set
  * `namegen.exhaust_rules(name)` — returns all expanded plain rules for a set
  * `namegen.clear_cache()` — clears parsed sets and discovered page index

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
    _VERSION = "LuaNameGen (SilverBullet Space Lua port) v1.0.0",
    _DESCRIPTION = "A fantasy name generator library for SilverBullet",
    _URL = "https://github.com/LukeMS/lua-namegen",
}

-- Cached parsed generator definitions, keyed by set name
local namegen_generators_list = {}
-- Cached mapping of set name -> SilverBullet page path (built lazily)
local set_pages = nil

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

-- ======================
--  LAZY DISCOVERY & LOADING
-- ======================

local function discover_sets()
    if set_pages ~= nil then
        return set_pages
    end
    set_pages = {}
    local pages = space.listPages()
    for _, page in ipairs(pages) do
        local p = page.name
        if string.sub(p, 1, #DATA_PREFIX) == DATA_PREFIX then
            local set_name = basename(p)
            set_pages[set_name] = p
        end
    end
    return set_pages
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
    local pages = discover_sets()
    local page_path = pages[name]
    if page_path == nil then
        error(string.format("The name set \"%s\" has not been found under %s.", name, DATA_PREFIX))
    end
    parse_page(page_path)
    return namegen_generators_list[name]
end

local function clear_cache()
    namegen_generators_list = {}
    set_pages = nil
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
