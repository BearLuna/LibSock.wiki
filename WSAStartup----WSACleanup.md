WSAData init_data;

[WSAStartup](https://msdn.microsoft.com/ko-kr/library/windows/desktop/ms742213(v=vs.85).aspx)(MAKEWORD(2, 2), &init_data);

[WSACleanup](https://msdn.microsoft.com/ko-kr/library/windows/desktop/ms741549(v=vs.85).aspx)();
