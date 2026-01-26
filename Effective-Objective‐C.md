Effective Objective-C 2.0
---
ISBN: 978-986-276-9720

### 1. 理解runtime
* ##### objc_msgSend
[53-57]\
在物件上被呼叫的訊息看起來就像：
```objc
id returnValue = [someObject messageName:parameter];
id returnValue = [receiver selector:parameter];
id returnValue = objc_msgSend(someObject, @selector(messageName:), parameter);
```
* **someObject**: receiver
* **messageName**: selector
* **messageName:parameter**: message

`objc_msgSend`函式一一檢視接收者實作的方法清單，如果有找到與selector名稱相符的方法，就跳進該實作，沒有的話，便往繼承階層結構上方尋找。如果最後都沒有找到，message forwarding便介入。\
message forwarding可以當成是異常處理，現在不需過度考慮，objc已經在淘汰。\
`objc_msgSend`可以當作以C語言的方式將`[receiver selector:parameter]`要接收訊息的方式呼叫
```c
/**
Format:
return_type objc_msgSend(id self, SEL cmd, ...)
Header:
#include <objc/message.h>
*/
// Define function pointer and convert from objc_msgSend
void (*imp)(Class, SEL, const char*) = (void (*)(Class, SEL, const char*))objc_msgSend;
Class pluginClass = objc_getClass("YoloFfiPlugin");
SEL selector = sel_registerName("printMessage:");
imp(pluginClass, selector, message);
```
將想要傳入的參數類型定義好，就能正常呼叫[使用](https://github.com/cia1099/yolo_ffi/blob/main/src/print.cpp#L33-L35)，因此在OC的invoking message每一個方法都可以被想象成是C函數`objc_msgSend`的類型定義。

### 2. 理解GCD(Grand Central Dispatch)
* ##### dispatch queue基本觀念是lock
[212, 213]\
可以改寫`@synchronized`和`NSLock`的寫法，讓代碼更具有可讀和維護性
```objc
@implement
_syncQueue = dispatch_queue_create("com.effectiveobjectivec.syncQueue", NULL);

- (NSString*)getSth {
    // __block關鍵字讓Closure能夠修改該變數
    __block NSString* localSth;
    dispatch_sync(_syncQueue, ^{
        localSth = self._sth;
    });
    return localSth;
}
- (void)setSth:(NSString*)value {
    dispatch_barrier_async(_syncQueue, ^{
        self._sth = value;
    });
}
@end
```
* ##### dispatch group
[224]\
用group的好處是可以在任務結束後callback，通知背景作業完成
```objc
dispatch_queue_t highQueue = dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_HIGH,0);
dispatch_queue_t queue = dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT,0);
dispatch_group_t group = dispatch_group_create();

for(id object in collection){
    dispatch_group_async(group, queue, ^{
        [object performTask];
    })
}
for(id object in highObjects){
    dispatch_group_async(group, highQueue, ^{
        [object performTask];
    })
}

dispatch_queue_t mainQueue = dispatch_get_main_queue();
dispatch_group_notify(group, mainQueue, ^{
    // 完成任務之後的處理
});
```
假如所有任務都被排進同一個queue，那麼group就沒什麼意義，因為任務全都會循環執行，可以在排好任務後再排進一個block，就相當於callback的效果。
```objc
dispatch_queue_t queue = dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT,0);
for(id object in collection){
    dispatch_async(queue, ^{
        [object performTask];
    })
}
dispatch_async(queue, ^{
    // 完成任務之後的處理
});
```
* ##### dispatch_once取代@synchronized鎖
[229]\
尤其是在Singleton模式在初始化instance時最有幫助
```objc
@implementation EOCClass

// MARK:- old
+ (id)sharedInstance {
    static EOCClass* sharedInstance = nil;
    @synchronized(self) {
        if(!sharedInstance){
            sharedInstance = [[self alloc] init];
        }
    }
    return sharedInstance;
}
// MARK: - new
+ (id)sharedInstance {
    static EOCClass* sharedInstance = nil;
    static dispatch_once_t onceToken;
    dispatch_once(&onceToken, ^{
        sharedInstance = [[self alloc] init];
    })
    return sharedInstance;
}

@end
```
給定token確保block只被執行一次，傳進來的token必須是完全相同的，意味著在static或global作用域中宣告該token變數

### 3. 聲明類型的常數
[14-16]\
用`#define kVAR 1`和`static const int kVAR = 1`一樣只會在定義的當前文件可見，不會是全局變數(extern)，整個process可見；而用`static const`的好處是可以聲明類型。\
通常在Header檔裡寫**extern**，然後在所有引入這個.h的某一個實作檔(.cpp, .m)來定義這個**extern**全局變量，交給編譯器來檢查是否所有引入的實作檔至少有一個定義或是重複定義了這個全局變量的錯誤。
```objc
// In .h
extern NSString* const kName;
// In .m
NSString* const kName = @"Enumeration";
// #define ANIMATION_DURATION 0.3 //bad
static const NSTimeInterval kAnimationDuration = 0.3; //good
```

### 4. Literals
[9-13]\
用literal來建構`NSObject`物件更為簡潔
```objc
NSString* str = [NSString stringWithUTF8String:"Shit"];
NSString* str = @"Shit";

NSNumber* a = @1
NSNumber* fNum = @3.14f
NSNumber* dNum = @3.14159
NSNumber* isGood = @YES

NSMutableArray* mutable = [@[@1,@2,@3,@4,@5] mutableCopy];
NSMutableDictionary* dict = [@{} mutableCopy];
dict[@"key1"] = @"value1";
dict[@"key2"] = @"value2";
```

### 5. 循環指針
[171-173]\
`weak`和`unsafe_unretained`都不會增加ARC的引用計數，但是用`weak`指向的對象如果被釋放了，會自動被設定為`nil`；而`unsafe_unretained`仍然會指向被釋放資源的記憶體地址，潛在的引用空指針越界錯誤。
