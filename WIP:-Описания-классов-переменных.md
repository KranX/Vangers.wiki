# 3d/3dgraph.h

Основные глобальные переменные

- `ViewX, ViewY, ViewZ` - где находится камера

# sqexp.h

## `iGameMap`

Основной класс ответственный за логику отрисовки карты высот

- **Методы/переменные**
    - `xsize`, `ysize` - размеры области отрисовки
    - `xside`, `yside` - половина размера области отрисовки
    - `xc`, `yc` - положение центра области отрисовки
    - `x`, `y` - лево, верх области отрисовки. Помоему используется не часто
    - `draw()`
    - `change(int Dx,int Dy,int mode,int xcenter,int ycenter)`

        Выставляет центр и границы экрана карты высот

        - `Dx, Dy` - половина размера области отрисовки по горизонтали/вертикали
        - `mode` - ... Обычно `0`
        - `xcenter/ycenter` - положение центра области отрисовки на экране

# vmap.h ``

## `vrtMap`

Класс непосредственно рендерящий карту высот

# road.cpp

Основная игровая логика

- **Глобальные методы/переменные**
    - `set_screen(int Dx,int Dy,int mode,int xcenter,int ycenter)`  - меняет границы экрана карты высот. Просто вызывает  `iGameMap::change(...)`

# actint.h

- **Глобальные методы/переменные**
    - `change_screen(int mode)` - вызывается из `actIntDispatcher::change_mode()`. Меняет "рамку" и выставляет центр и границы экрана карты высот исходя из положения и размеров "рамки" (`curIbs` )

            aScrDisp -> change_ibs(mode);
            aScrDisp -> flags &= ~AS_FULL_REDRAW;
            set_screen(
              aScrDisp -> curIbs -> SideX,
              aScrDisp -> curIbs -> SideY,
              0,
              aScrDisp -> curIbs -> CenterX,aScrDisp -> curIbs -> CenterY
            );

## `actIntDispatcher`

 Менеджер GUI. Занимается и интерфейсами в Эскейвах (все методы начинающиеся с `i_` ), и интерфейсами на игровом экране. Не отрисовывает диалог, который появляется при нажатии на Esc (*Pause screen*). 

[ActIntDispatcher Flags](https://www.notion.so/ActIntDispatcher-Flags-b62c2de2aa9f438990521a7496bd7a46)

[Event codes](https://www.notion.so/Event-codes-389c65f14e204e8e8b7ed80a17d509a9)

- **Методы/переменные**:
    - `flags` - флаги (см. **ActIntDispatcher Flags**)
    - `curIbs` - "Рамка" внутри которой отрисовывается мир, vMap.
    - `redraw()`  - отрисовка на поверхности
    - `flush()`
    - `i_redraw()`- отрисовка в эскейве
    - `i_flush()`
    - `change_mode()` - вызывается после смены режима GUI: `AS_INV_MODE` - Открыт инвентарь, `AS_INFO_MODE` - основной экран.
    - `change_ibs()` - переключить "рамку"
    - `EventQuant()` - обработка эвентов GUI. см. **Event Codes**. Основные коды:
        - `EV_CHANGE_MODE` - переключить режим

                case EV_CHANGE_MODE:
                				change_mode();

        - `EV_SET_MODE` - установить режим `event->data`.

                case EV_SET_MODE:
                				if(p -> data != curMode)
                					change_mode();

        - `EV_CHANGE_SCREEN` - ~~По-моему не используется, как и многие другие флаги. Только если~~ код эвента передается как число, а не именованая константа. Отличается от change_mode, тем что не перерисовывает GUI элементы

                case EV_CHANGE_SCREEN:
                	if(curScrMode != p -> data){
                		prevScrMode = curScrMode;
                		curScrMode = p -> data;
                		change_screen(p -> data);
                	}

        - `EV_FULLSCR_CHANGE` - переключение на полноэкранный режим и обратно (`AS_FULLSCR` )

                case EV_FULLSCR_CHANGE:
                	flags ^= AS_FULLSCR;
                	if(flags & AS_FULLSCR){
                //					hideUi();
                		set_screen(XGR_MAXX/2 - 0,XGR_MAXY/2 - 0,0,XGR_MAXX/2,XGR_MAXY/2);
                		XGR_MouseHide();
                		XGR_MouseSetPromptData(NULL);
                	}
                	else {
                		flags &= ~AS_FULL_REDRAW;
                		flags &= ~AS_TEXT_MODE;
                //					showUi();
                		set_screen(curIbs -> SideX,curIbs -> SideY,0,curIbs -> CenterX,curIbs -> CenterY);
                		XGR_MouseShow();
                		if(curMode == AS_INV_MODE){
                			XGR_MouseSetPromptData(invPrompt);
                		}
                		else {
                			if(curMode == AS_INFO_MODE){
                				XGR_MouseSetPromptData(infPrompt);
                			}
                		}
                	}

        - `EV_TELEPORT`

                case EV_TELEPORT:
                	if(wMap){
                		aciWorldIndex = wMap -> world_ptr[p -> data] -> uvsID;
                		aciPrevJumpCount = -1;
                		if(!(flags & AS_FULLSCR)){
                			flags |= AS_FULLSCR;
                			flags &= ~AS_TEXT_MODE;
                			set_screen(
                				XGR_MAXX/2 - 0,
                				XGR_MAXY/2 - 0,
                				0,
                				XGR_MAXX/2,XGR_MAXY/2
                			);
                			XGR_MouseSetPromptData(NULL);
                			XGR_MouseHide();
                		}
                		lock();
                	}

        - `EV_ENTER_TEXT_MODE` , `ACI_SHOW_TEXT`

                case EV_ENTER_TEXT_MODE:
                case ACI_SHOW_TEXT:
                	if(!(flags & AS_FULLSCR)){
                		flags |= AS_FULLSCR;
                		XGR_MouseSetPromptData(NULL);
                //					hideUi();
                		set_screen(XGR_MAXX/2 - 0,XGR_MAXY/2 - 0,0,XGR_MAXX/2,XGR_MAXY/2);
                		XGR_MouseHide();
                	}
                	ScrTextData -> color = aciTEXT_COLOR;
                	flags |= AS_TEXT_MODE;

        - `EV_LEAVE_TEXT_MODE`, `ACI_HIDE_TEXT`

                case EV_LEAVE_TEXT_MODE:
                case ACI_HIDE_TEXT:
                	if(flags & AS_FULLSCR){
                		flags &= ~AS_FULL_REDRAW;
                		flags &= ~AS_FULLSCR;
                //					showUi();
                		set_screen(curIbs -> SideX,curIbs -> SideY,0,curIbs -> CenterX,curIbs -> CenterY);
                		XGR_MouseShow();
                		if(curMode == AS_INV_MODE)
                			XGR_MouseSetPromptData(invPrompt);
                		if(curMode == AS_INFO_MODE)
                			XGR_MouseSetPromptData(infPrompt);
                	}
                	ScrTextData -> clear();
                	flags &= ~AS_TEXT_MODE;

        - `ACI_LOCK_INTERFACE` , `ACI_UNLOCK_INTERFACE`

                case ACI_LOCK_INTERFACE:
                	if(!(flags & AS_FULLSCR)){
                		flags |= AS_FULLSCR;
                		flags &= ~AS_TEXT_MODE;
                //					hideUi();
                		set_screen(XGR_MAXX/2 - 0,XGR_MAXY/2 - 0,0,XGR_MAXX/2,XGR_MAXY/2);
                		XGR_MouseHide();
                		XGR_MouseSetPromptData(NULL);
                	}
                	lock();
                	break;
                case ACI_UNLOCK_INTERFACE:
                	if(flags & AS_FULLSCR){
                		flags &= ~AS_FULL_REDRAW;
                		flags &= ~AS_FULLSCR;
                //					showUi();
                		set_screen(curIbs -> SideX,curIbs -> SideY,0,curIbs -> CenterX,curIbs -> CenterY);
                		if(curMode == AS_INV_MODE)
                			XGR_MouseSetPromptData(invPrompt);
                		if(curMode == AS_INFO_MODE)
                			XGR_MouseSetPromptData(infPrompt);
                		XGR_MouseShow();
                	}
                	unlock();
                	break;

        - `EV_ENTER_CHAT` , `EV_LEAVE_CHAT`

                case EV_ENTER_CHAT:
                	if(!(flags & AS_FULLSCR)){
                		flags |= AS_FULLSCR;
                		flags &= ~AS_TEXT_MODE;
                //					hideUi();
                		set_screen(XGR_MAXX/2 - 0,XGR_MAXY/2 - 0,0,XGR_MAXX/2,XGR_MAXY/2);
                		XGR_MouseSetPromptData(NULL);
                		XGR_MouseHide();
                	}
                	lock();
                	iChatInit();
                	flags |= AS_CHAT_MODE;
                case EV_LEAVE_CHAT:
                	if(flags & AS_FULLSCR){
                		flags &= ~AS_FULL_REDRAW;
                		flags &= ~AS_FULLSCR;
                //					showUi();
                		set_screen(curIbs -> SideX,curIbs -> SideY,0,curIbs -> CenterX,curIbs -> CenterY);
                		XGR_MouseShow();
                		if(curMode == AS_INV_MODE)
                			XGR_MouseSetPromptData(invPrompt);
                		if(curMode == AS_INFO_MODE)
                			XGR_MouseSetPromptData(infPrompt);
                	}
                	unlock();
                	iChatFinit();
                	flags &= ~AS_CHAT_MODE;
                	break;

        - `EV_ACTIVATE_MENU` - пока не ясно где активируется

                case EV_ACTIVATE_MENU:
                	if(curMode == AS_INFO_MODE){
                		m = get_menu(p -> data);
                		if(!m)
                			ErrH.Abort("Bad event data...");
                		if(m -> trigger){
                			if(m -> trigger -> flags & B_PRESSED)
                				m -> flags &= ~FM_ACTIVE;
                			else
                				m -> flags |= FM_ACTIVE;
                		}
                		else
                			m -> flags ^= FM_ACTIVE;
                		m -> curItem = m -> get_fnc_item(m -> curFunction);
                		if(m -> VItems < m -> items -> Size)
                			m -> firstItem = m -> curItem;
                		else
                			m -> firstItem = (fncMenuItem*)m -> items -> first;
                
                		m -> set_redraw();
                	}

        - *Остальные евенты не относятся к set_screen*
    - `KeyQuant()` - Обработка мыши и клавиатуры
    - `send_event(int cd,int dt,actintItemData* p)`

# aci_src.h

## `aciScreenDispatcher`

Менеджер панелей, которые появляются при нажатии на Esc (*Pause screen*). Каждую панель опиcывает класс `aciScreen` .

# iscreen.h

Логика отрисовки интерфейса с картой высот (*pseudo 3d*)

## `iScreenElement`

Элемент *pseudo 3d* интерфейса (абстрактный класс)

## `iBitmapElement : iScreenElement`

Элемент *pseudo 3d* интерфейса, карта высот загружается из *.bmp* файла. (Например: *resource/iscreen/bitmap/*.bmp)*

# imap_fnc.cpp

Функции относящиеся к рендерингу *pseudo 3d* интерфейса

# ivmap.h

## `ivrtMap`

Карта высот в интерфейсе, отрисовка

- **Методы/переменные**
    - `accept()` Изначальная отрисовка карты, расстановка высот