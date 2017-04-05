defined in `match.h`

Want type dependent compile-time pattern match/switch?

```C++
std::string s = "12";
cout << match(s
	,[](int& i) { return "int"; }
	,[](bool& b) { return "bool"; }
	,[](std::string& s) -> auto& { s += " GAV"; return s; }
	,[](auto j) { cout << "default one"; return j; }
);
```

The last one "case" could be auto (aka default case in C switch).