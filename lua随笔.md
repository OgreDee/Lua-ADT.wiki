1. Dee的lua随笔

## 关于遍历
**for>pairs>ipairs**
```lua
local t = {}
for i = 1, 10000 * 1000 do
    t[i] = i
end

local start = os.clock()

for i, v in ipairs(t) do

end

print("ipairs: " ..(os.clock() -start))


start = os.clock()
for i, v in pairs(t) do

end

print("pairs: " ..(os.clock() -start))

start = os.clock()
for i = 1, #t do
    local inf = t[i]
end

print("for: " ..(os.clock() -start))

---ipairs: 0.557
---pairs: 0.518
---for: 0.147
```