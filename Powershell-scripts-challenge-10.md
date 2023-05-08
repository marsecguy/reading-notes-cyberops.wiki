# Create Powershell scripts to: 

## Print to the terminal screen all active processes ordered by highest CPU time consumption at the top.
Get-Process | Sort-Object CPU -Descending | Format-Table Id, ProcessName, CPU -AutoSize


## Print to the terminal screen all active processes ordered by highest Process Identification Number at the top.
Get-Process | Sort-Object Id -Descending | Format-Table Id, ProcessName, CPU -AutoSize


## Print to the terminal screen the top five active processes ordered by highest Working Set (WS(K)) at the top.
Get-Process | Sort-Object WorkingSet -Descending | Select-Object -First 5 Id, ProcessName, WorkingSet -AutoSize


## Start a browser process (such as Google Chrome or MS Edge) and have it open https://owasp.org/www-project-top-ten/.
$chromePath = "C:\Program Files (x86)\Google\Chrome\Application\chrome.exe"
$url = "https://owasp.org/www-project-top-ten/"

Start-Process $chromePath $url


## Start the process Notepad ten times using a for loop.
for ($i = 1; $i -le 10; $i++) {
    Start-Process notepad
}


## Close all instances of the Notepad.
Get-Process notepad | Foreach-Object { $_.CloseMainWindow() | Out-Null }


## Kill a process by its Process Identification Number. Choose a process whose termination won’t destabilize the system, such as Google Chrome or MS Edge.$chromeProcesses = Get-Process chrome
$chromePid = $chromeProcesses.Id | Out-GridView -Title "Select Google Chrome Process to Kill" 
Stop-Process -Id $chromePid -Force

Resource credit: ChatGPT was utilized to help research the proper syntax for these commands. 