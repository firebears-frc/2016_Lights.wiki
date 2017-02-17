    Description=Fadecandy server
    After=multi-user.target
    
    [Service]
    Type=forking
    Restart=always
    RestartSec=1
    ExecStart=/etc/fadecandy-package-02/bin/fcserver-rpi /home/pi/fcserver.config
    
    [Install]
    WantedBy=multi-user.target