## Linux

Systemd service example for web app:

    [Unit]
    Description=KronoMata Web Application

    [Service]
    WorkingDirectory=/home/bnickel/KronoMata/Publish/Web
    ExecStart=/usr/bin/dotnet /home/bnickel/KronoMata/Publish/Web/KronoMata.Web.dll
    SyslogIdentifier=KronoMataWeb

    [Install]
    WantedBy=multi-user.target