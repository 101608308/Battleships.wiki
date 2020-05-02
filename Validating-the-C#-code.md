Referring to the converted code’s functionality, it follows the coding standards of C#.
The check list of functions are as follows:
1.	“using” is a little construct built into a programming language as it calls dispose when the program flow leaves the scope. An example of this is in DeploymentController.cs:
“using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Globalization;
using System.IO;
using System.Linq;
using System.Reflection;
using System.Runtime.CompilerServices;
using System.Security;
using System.Text;
using System.Threading.Tasks;
using Microsoft.VisualBasic;
using SwinGameSDK;”

2.	Casing is generally a naming process which enables in minimizing the complexity of the code. An example of PascalCasing is used in DiscoveryController.cs
“ public static void HandleDiscoveryInput()
    {
        if (SwinGame.KeyTyped(KeyCode.VK_ESCAPE))
            AddNewState(GameState.ViewingGameMenu);

        if (SwinGame.MouseClicked(MouseButton.LeftButton))
            DoAttack();
    }”

3.	Use of variables are a way of saving a lot of redundancy but it agile the flexibility of the code. The converted C# code did not employ variables, however, an example of it is as follows
var person = new Person(id);

var result = await _someApiClient.GetAsync(id, cancellationToken);

for(var i = 0; i < max; i++)
{
    // i is implicitly typed
}

4.	Declaring variables is very important and doing it to their close use is necessary. As they are initialized first to their properties before they are used. An example in the converted code is shown in MenuController.cs
if (SwinGame.MouseClicked(MouseButton.LeftButton))
        {
            int i;
            for (i = 0; i <= _menuStructure[menu].Length - 1; i++)
5.	Code File Organization You should only put one class, interface, struct, or enum in a single file. This makes the code base easier to navigate. For this same reason, code should be organized in folders within the projects. A project is a collection of files that are related. The namespace should match the project name and the directory path it’s located in. 
An example of enum can be found in DeploymentController.cs
foreach (ShipName sn in Enum.GetValues(typeof(ShipName)))
        {
            int i;
            i = Int(sn) - 1;
            if (i >= 0)
            {
                if (sn == _selectedShip)
                    SwinGame.DrawBitmap(GameImage("SelectedShip"), SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT);
            }
        }
