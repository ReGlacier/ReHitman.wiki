Force update model view 
-----------------------

From `bool __thiscall ZHM3Actor::changeNormalCloth(ZHM3Actor *this)` at 0x00633830

```
renderDrawD3D = ZRenderD3D::getRenderDraw();
      LOBYTE(v3) = (*(int (__thiscall **)(int, ZEntityLocator *, signed int))(*(_DWORD *)renderDrawD3D + 0x68))(
                     renderDrawD3D,
                     currentActor->m_actorInfo,
                     1);
```

Add action to any geom (M13 table as example)
----------------------------------------------

```
if (ImGui::Button("Add action"))
        {
            auto pSceneCOM = engineDb->GetSceneCom();
            if (!pSceneCOM) return;

            Glacier::ZREF tableRef;

            HF::Hook::VFHook<decltype(pSceneCOM)>::invoke<void, const char*, Glacier::ZREF*>(
                    (std::intptr_t*)pSceneCOM,
                    31,
                    "M13Table",
                    &tableRef);

            Glacier::ZGEOM* pTable = tableRef ? Glacier::ZGEOM::RefToPtr(tableRef) : nullptr;
            spdlog::info("Gotcha: {:8X}", tableRef);
            spdlog::info("GEOMs: {:8X}", (int)pTable);

            if (pTable) {
                using AddCUIAction_t = int(__cdecl*)(Glacier::ZGEOM*, const char* pLocalizedStr, const char* pToken, int unknownKind, uint16_t command, std::intptr_t receiver, int, int);
                auto AddCUIAction = (AddCUIAction_t)0x005D3C10;
                auto r = AddCUIAction(pTable, "Burn Alex", "Burn Alex", 5, 0, 0, 0, 1000);
                spdlog::info("AddCUIAction returns {:8X}", r);
            }
        }
```