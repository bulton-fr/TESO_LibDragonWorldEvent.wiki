To find POI ids from poi index

```
function LibWorldEvents.HarrowStorms.ZoneInfo:searchPoiIds()
    local poiId = 1
    local maxId = 3000

    local poiList = {}
    for listIdx, zoneData in ipairs(self.list) do
        local zoneIdx = GetZoneIndex(zoneData.zoneId)

        d(zo_strformat("ZoneId #<<1>> -> zoneIdx = <<2>>", zoneData.zoneId, zoneIdx))

        for localIdx, poiIdx in ipairs(zoneData.list.poiIndices) do
            if poiList[zoneIdx] == nil then
                poiList[zoneIdx] = {}
            end

            poiList[zoneIdx][poiIdx] = true
        end
    end

    for poiId=1,maxId do
        local zoneIdx, poiIdx = GetPOIIndices(poiId)

        if zoneIdx and poiIdx then
            if poiList[zoneIdx] ~= nil then
                if poiList[zoneIdx][poiIdx] ~= nil then
                    d(zo_strformat("poi #<<1>> -> ZoneIdx=<<2>> / PoiIdx=<<3>>", poiId, zoneIdx, poiIdx))
                end
            end
        end
    end
end
```