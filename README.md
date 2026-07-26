[Русский]


Для того чтобы активировать режим разработчика при помощи моего файла вам всего лишь необходимо перейти в корневую папку игры
Например с помощью Steam, Свойства, Установленные файлы, Обзор.
Затем перейти в папку Survival/Scripts/game и уже туда переместить мой файл *SurvivalGame.lua*.
Там уже будет файл с таким же названием, его нужно всего лишь заменить.
Для того чтобы в будущем снова вернуть режим выживания вы можете его перенести на рабочий стол оригинал файла SurvivalGame и в будущем меня файлы местами


[English]


To activate developer mode using my file, simply navigate to the game's root folder.
For example, using Steam, select Properties, Installed Files, and then Browse.
Then navigate to the Survival/Scripts/game folder and move my *SurvivalGame.lua* file there.
There will already be a file with the same name; you just need to replace it.
To restore Survival Mode in the future, you can move the original SurvivalGame file to your desktop and then swap the files.

Список команд | list of commands

/ammo [количество] - дать патроны (по умолчанию 100) | give ammo as a default 100

/spudgun Выдаёт картофельную пушку | give potato gun

/gatling - дать картофельный пулемёт | give potato machine gun

/shotgun - дать картофельный дробовик | give potato shotgun

/sunshake - дать 1 солнечный коктейль | give 1 sunshake

/baguette - дать 1 багет возрождения | give 1 baguette of revival

/keycard - дать 1 ключ-карту | give 1 keycard

/powercore - дать 1 энергоядро | I don't know how to translate ot truth

/components [количество] - дать компоненты (по умолчанию 10) | give components as a default 10

/foodplease - дать по 5 каждого съедобного типа | give 5 types of food

/seedsplease - дать 20 каждого семени и почву | give 20 seeds and soil

/tumble [вкл/выкл] - включить/выключить ragdoll | on/off ragdoll

/god - режим бога (персонаж не получает урон) | god mode

/limited - переключить на ограниченный инвентарь | You can't give anything as in creative mode

/unlimited - переключить на безлимитный инвентарь | creative mode

/timeofday [число] - установить время суток (0.0-0.9999) | change time of the day

/timeprogress [вкл/выкл] - включить/выключить течение времени | on/off passage of time

/spawn [имя_юнита] [количество] - заспавнить юнита (woc, tapebot, totebot, haybot)

/starterkit [имя] - дать стартовый набор (start, trashbot, mechanic, tutorial, pipe, food, seed) | gives you starter kit

/die - убить игрока | kill the player

/unstuck - вытащить игрока из застревания | get a player out of a jam

/sethp [число] - установить здоровье | You can write number of HP that you want

/setbreath [число] - установить дыхание | time of breathing under water

/aggroall - все враждебные юниты заметят игрока | all hostile units will notice the player

/stopraid - отменить все рейды | cancel all raids

/disableraids [вкл/выкл] - отключить рейды | put away raids

/noaggro [вкл/выкл] - переключить режим агро | on/off agro mode




P.s код написан иишкой (дипсик) некоторые команды могут не работать я все не проверял, но самое главное /unlimited и /god, работает мной проверено.

The code was written by AI (deepseek), some commands may not work, I haven't tested everything, but the most important ones are /unlimited and /god, they work, I've verified that.

Если у некоторых возникают проблемы попробуйте в параметры запуска игры написать -dev

If someone have problems, you can try to write -dev in the game launch parameters.
