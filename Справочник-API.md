# Инициализация

## SE_Init()

**Описание:**
Функция инициализации. Её необходимо единожды выполнить перед выполнением каких либо скриптов. На загрузку/компиляцию она никак не влияет.


# Загрузка и компиляция скрипта

## SE_LoadScriptBin.SE_Script(FileName$)

**Описание:**
Загружает скрипт из скомпилированного файла.  

**Параметры:**
**FileName$** - Имя файла, который нужно загрузить.  

**Пример:**
```
Local Script.SE_Script=SE_LoadScriptBin.SE_Script("my_script.sky")
```


## SE_LoadScriptText.SE_Script(FileName$)

**Описание:**
Компилирует и загружает скрипт из текстового файла напрямую, минуя стадию сохранения в бинарный файл.

**Параметры:**
**FileName$** - Имя файла, который нужно скомпилировать загрузить.  

**Пример:**
```
Local Script.SE_Script=SE_LoadScriptText.SE_Script("my_script.txt")
```


## SE_CompileScript(InFileName\$, OutFileName$)

**Описание:**
Производит компиляцию скрипта в бинарный файл. Файлы такого типа загружаются быстрее. После компиляции, такой файл можно загрузить командой SE_LoadScriptBin()

**Параметры:**
**InFileName$** - Иcходное имя файла.  
**OutFileName$** - Конечное имя файла.

**Пример:**
```
SE_CompileScript("script.txt", "my_script.sky") 
Local Script.SE_Script=SE_LoadScriptBin.SE_Script("my_script.sky")
```


## SE_DeleteScript(Script.SE_Script)

**Описание:**
Удаляет скрипт из памяти. При удалении скрипта, его экземпляры (инстансы) не удаляются. Их необходимо удалить самостоятельно.

**Параметры:**
**Script.SE_Script** - Скрипт который необходимо удалить.

**Пример:**
```
SE_CompileScript("script.txt", "my_script.sky")
Local Script.SE_Script=SE_LoadScriptBin.SE_Script("my_script.sky")
SE_DeleteScript(Script)
```


# Глобальные функции

## Подключение функций
### SE_InvokeGlobalFunction(FunctionName$)

**Описание:**
Позволяет выполнить пользовательскую функцию описанную в программе Blitz3D, вызванную при выполнении скрипта. Эту функцию нельзя вызывать, но по мере включения всё новых и новых функции, её необходимо модифицировать. Вызов функции осуществляется посредством проверки совпадения имени. Тоесть посредством IF и/или Select-Case. Как именно будет осуществляться проверка - пользователь решает сам. По умолчанию в теле функции включена только базовая библиотека.

**Примечание:** Имена функций игнорируют регистр, поэтому если вы поставите сравнение, например `If FunctionName="Print" Then Print("Hello world!")`, то у вас никогда не выполнится функция `Print()`.

**Параметры:**
**FunctionName$** - Имя функции которую необходимо вызвать.

**Пример:**
```
Function SE_InvokeGlobalFunction(FunctionName$)
	If SE_BL_Math(FunctionName$) Then Return
	If SE_BL_Str(FunctionName$) Then Return
	If SE_BL_Array(FunctionName$) Then Return
	
	If FunctionName$ = "my_function" then MyFunction()
End Function
```

## Получение параметров глобальных функций

Данная группа функций позволяет получать переданные глобальной функции параметры при вызове


### SE_IntArg%(Index, DefValue%=0)

**Описание:**
Позволяет получить аргумент вызванной глобальной функции по индексу. Особенность этой функции отличается в том, что она получает СТРОГО целые значения. Если индекс аргумента выходит за рамки количества аргументов или имеет другой тип значения, то возвращается значение по умолчанию указанное в качестве параметра **DefValue%**

**Параметры:**
**Index** - Индекс аргумента. Должен быть в радиусе от \[0, количество аргументов).  
**DefValue%=0** - Значение возвращаемое по умолчанию.

**Пример:**
```
Function SE_InvokeGlobalFunction(FunctionName$)
	If SE_BL_Math(FunctionName$) Then Return
	If SE_BL_Str(FunctionName$) Then Return 
	If SE_BL_Array(FunctionName$) Then Return
	
	If FunctionName="print"
		Print(SE_IntArg(0, 9999))
	EndIf
End Function
```


### SE_FloatArg#(Index, DefValue#=0)

**Описание:**
Позволяет получить аргумент вызванной глобальной функции по индексу. Особенность этой функции отличается в том, что она получает СТРОГО значения с плавающей точкой. Если индекс аргумента выходит за рамки количества аргументов или имеет другой тип значения, то возвращается значение по умолчанию указанное в качестве параметра **DefValue#**

**Параметры:**
**Index** - Индекс аргумента. Должен быть в радиусе от \[0, количество аргументов).  
**DefValue#=0** - Значение возвращаемое по умолчанию.

**Пример:**
```
Function SE_InvokeGlobalFunction(FunctionName$)
	If SE_BL_Math(FunctionName$) Then Return
	If SE_BL_Str(FunctionName$) Then Return 
	If SE_BL_Array(FunctionName$) Then Return
	
	If FunctionName="print"
		Print(SE_FloatArg(0, 1.5))
	EndIf
End Function
```


### SE_StringArg%(Index, DefValue$="")

**Описание:**
Позволяет получить аргумент вызванной глобальной функции по индексу. Особенность этой функции отличается в том, что она получает СТРОГО строковые значения. Если индекс аргумента выходит за рамки количества аргументов или имеет другой тип значения, то возвращается значение по умолчанию указанное в качестве параметра **DefValue$**

**Параметры:**
**Index** - Индекс аргумента. Должен быть в радиусе от \[0, количество аргументов).  
**DefValue$=""** - Значение возвращаемое по умолчанию.

**Пример:**
```
Function SE_InvokeGlobalFunction(FunctionName$)
	If SE_BL_Math(FunctionName$) Then Return
	If SE_BL_Str(FunctionName$) Then Return 
	If SE_BL_Array(FunctionName$) Then Return
		
	If FunctionName="print"
		Print(SE_StringArg(0, "undefined"))
	EndIf
End Function
```


### SE_PointerArg.SE_Value(Index)

**Описание:**
Позволяет получить аргумент вызванной глобальной функции по индексу. Возвращаемое значение является указателем на переменную которая былоа передана при вызове функции в качестве аргумента. Далее по этому указателю можно установить любое значение с помощью функций **SE_SetValue()** и **SE_SetArray()**.

**Параметры:**
**Index** - Индекс аргумента. Должен быть в радиусе от \[0, количество аргументов).

**Пример:**
```
Function SE_InvokeGlobalFunction(FunctionName$)
	If SE_BL_Math(FunctionName$) Then Return
	If SE_BL_Str(FunctionName$) Then Return 
	If SE_BL_Array(FunctionName$) Then Return
	
	If FunctionName="get_x"
		SE_SetValue(SE_PointerArg(0), "100", SE_INT)
	EndIf
End Function
```


### SE_ArrayArg.SE_Value(Index)

**Описание:**
Позволяет получить аргумент вызванной глобальной функции по индексу. Возвращаемое значение является массивом переданным в качестве аргумента при вызове глобальной функции. Если индекс аргумента выходит за рамки количества аргументов или имеет другой тип значения, то возвращается значение **Null**

**Параметры:**
**Index** - Индекс аргумента. Должен быть в радиусе от \[0, количество аргументов).

**Пример:**
```
Function SE_InvokeGlobalFunction(FunctionName$)
	If SE_BL_Math(FunctionName$) Then Return
	If SE_BL_Str(FunctionName$) Then Return 
	If SE_BL_Array(FunctionName$) Then Return
	
	If FunctionName="set_vector"  
		Vec.SE_Array=SE_ArrayArg(0)
		
		If Vec<>Null  
			x#=SE_Array_GetValue(Vec, 0)
			y#=SE_Array_GetValue(Vec, 1)
			z#=SE_Array_GetValue(Vec, 2)
		EndIf
	EndIf
End Function
```


### SE_SetValue(Pointer.SE_Value, Value$, ValueType)

**Описание:**
Позволяет установить значение указателя.

**Параметры:**
**Pointer.SE_Value** - Указатель, значение которого нужно установить.  
**Value$** - Значение (целое, с плавающей точкой, строка)  
**ValueType** - Тип значения (SE_NULL, SE_INT, SE_FLOAT, SE_STRING)

**Пример:**
```
Function SE_InvokeGlobalFunction(FunctionName$)
	If SE_BL_Math(FunctionName$) Then Return
	If SE_BL_Str(FunctionName$) Then Return 
	If SE_BL_Array(FunctionName$) Then Return
	
	If FunctionName="get_x"
		SE_SetValue(SE_PointerArg(0), "100", SE_INT)
	EndIf
End Function
```


### SE_SetArray(Pointer.SE_Value, Array.SE_Array)

**Описание:**
Позволяет установить значение указателя.

**Параметры:**
**Pointer.SE_Value** - Указатель, значение которого нужно установить.  
**Array.SE_Array** - Массив который нужно поместить в переменную.

**Пример:**
```
Function SE_InvokeGlobalFunction(FunctionName$)
	If SE_BL_Math(FunctionName$) Then Return
	If SE_BL_Str(FunctionName$) Then Return 
	If SE_BL_Array(FunctionName$) Then Return
	
	If FunctionName="new_vec"
		Local Array.SE_Array=SE_Array_Create()  
		SE_SetValue(SE_Array_AddElement(Array), 0, SE_INT)
		SE_SetValue(SE_Array_AddElement(Array), 0, SE_INT)
		SE_SetValue(SE_Array_AddElement(Array), 0, SE_INT)
		SE_ReturnArray(Array)
	EndIf
End Function
```


### SE_ToIntArg%(Index, DefValue%=0)

**Описание:**
Позволяет получить аргумент вызванной глобальной функции по индексу и привести его к типу **Int**. Если индекс аргумента выходит за рамки количества аргументов или имеет тип значения **SE_POINTER** или **SE_ARRAY**, то возвращается значение по умолчанию указанное в качестве параметра **DefValue%**

**Параметры:**
**Index** - Индекс аргумента. Должен быть в радиусе от \[0, количество аргументов).  
**DefValue%=0** - Значение возвращаемое по умолчанию.

**Пример:**
```
Function SE_InvokeGlobalFunction(FunctionName$)
	If SE_BL_Math(FunctionName$) Then Return
	If SE_BL_Str(FunctionName$) Then Return 
	If SE_BL_Array(FunctionName$) Then Return
	
	If FunctionName="print"  
		Print(SE_ToIntArg(0, 9999))  
	EndIf
End Function
```


### SE_ToFloatArg#(Index, DefValue#=0.0)

**Описание:**
Позволяет получить аргумент вызванной глобальной функции по индексу и привести его к типу **Float**. Если индекс аргумента выходит за рамки количества аргументов или имеет тип значения **SE_POINTER** или **SE_ARRAY**, то возвращается значение по умолчанию указанное в качестве параметра **DefValue%**

**Параметры:**
**Index** - Индекс аргумента. Должен быть в радиусе от \[0, количество аргументов).  
**DefValue#=0** - Значение возвращаемое по умолчанию.

**Пример:**
```
Function SE_InvokeGlobalFunction(FunctionName$)
	If SE_BL_Math(FunctionName$) Then Return
	If SE_BL_Str(FunctionName$) Then Return 
	If SE_BL_Array(FunctionName$) Then Return
	
	If FunctionName="print"  
		Print(SE_ToFloatArg(0, 1.5))  
	EndIf
End Function
```


### SE_ToStringArg\$(Index, DefValue$="")

**Описание:**
Позволяет получить аргумент вызванной глобальной функции по индексу и привести его к типу **String**. Если индекс аргумента выходит за рамки количества аргументов или имеет тип значения **SE_POINTER** или **SE_ARRAY**, то возвращается значение по умолчанию указанное в качестве параметра **DefValue$**

**Параметры:**
**Index** - Индекс аргумента. Должен быть в радиусе от \[0, количество аргументов).  
**DefValue$=""** - Значение возвращаемое по умолчанию.

**Пример:**
```
Function SE_InvokeGlobalFunction(FunctionName$)
	If SE_BL_Math(FunctionName$) Then Return
	If SE_BL_Str(FunctionName$) Then Return 
	If SE_BL_Array(FunctionName$) Then Return
	
	If FunctionName="print"  
		Print(SE_ToStringArg(0, "undefined"))
	EndIf
End Function
```


### SE_ArgType(Index)

**Описание:**
Позволяет получить тип значения агрумента, глобальной функции по индексу

**Параметры:**
**Index** - Индекс аргумента. Должен быть в радиусе от \[0, количество аргументов).

**Пример:**
```
Function SE_InvokeGlobalFunction(FunctionName$)
	If SE_BL_Math(FunctionName$) Then Return
	If SE_BL_Str(FunctionName$) Then Return 
	If SE_BL_Array(FunctionName$) Then Return
	
	If FunctionName="print"
		Print(SE_ArgType(0))
	EndIf
End Function
```


### SE_ArgsToArray.SE_Array()

**Описание:**
Позволяет получить все аргументы, переданные функции в виде массива.

**Параметры:**
Отсутствуют

**Пример:**
```
Function SE_InvokeGlobalFunction(FunctionName$)
	If SE_BL_Math(FunctionName$) Then Return
	If SE_BL_Str(FunctionName$) Then Return 
	If SE_BL_Array(FunctionName$) Then Return
	
	If FunctionName="push_empty"
		Local Array.SE_Array = SE_ArgsToArray()
		SE_SetValue(SE_Array_AddElement(), "", SE_NULL)
	EndIf
End Function
```


## Возврат результатов глобальных функций


### SE_ReturnNull()

**Описание:**
Возвращает значение null после вызова глобальной функции.

**Параметры:**
Отсутствуют.

**Пример:**
```
Function SE_InvokeGlobalFunction(FunctionName$)
	If SE_BL_Math(FunctionName$) Then Return
	If SE_BL_Str(FunctionName$) Then Return
	If SE_BL_Array(FunctionName$) Then Return
	
	If FunctionName="get_null"  
		SE_ReturnNull()  
	EndIf
End Function
```


### SE_ReturnInt(Value%)

**Описание:**
Возвращает целочисленное значение после вызова глобальной функции.

**Параметры:**
**Value%** - Значение которое нужно вернуть в скрипт.

**Пример:**
```
Function SE_InvokeGlobalFunction(FunctionName$)
	If SE_BL_Math(FunctionName$) Then Return
	If SE_BL_Str(FunctionName$) Then Return
	If SE_BL_Array(FunctionName$) Then Return
	
	If FunctionName="add"  
		SE_ReturInt(SE_ToIntArg(0) + SE_ToIntArg(1))  
	EndIf
End Function
```


### SE_ReturnFloat(Value#)

**Описание:**
Возвращает значение с плавающей точкой, после вызова глобальной функции.

**Параметры:**
**Value#** - Значение которое нужно вернуть в скрипт.

**Пример:**
```
Function SE_InvokeGlobalFunction(FunctionName$)
	If SE_BL_Math(FunctionName$) Then Return
	If SE_BL_Str(FunctionName$) Then Return
	If SE_BL_Array(FunctionName$) Then Return
	
	If FunctionName="div"  
		SE_ReturFloat(SE_ToFloatArg(0)/SE_ToFloatArg(1))  
	EndIf
End Function
```


### SE_ReturnString(Value$)

**Описание:**
Возвращает строковое значение, после вызова глобальной функции.

**Параметры:**
**Value$** - Значение которое нужно вернуть в скрипт.

**Пример:**
```
Function SE_InvokeGlobalFunction(FunctionName$)
	If SE_BL_Math(FunctionName$) Then Return
	If SE_BL_Str(FunctionName$) Then Return
	If SE_BL_Array(FunctionName$) Then Return
	
	If FunctionName="concat"  
		SE_ReturString(SE_ToStringArg(0) + SE_ToStringArg(1))  
	EndIf
End Function
```


### SE_ReturnPointer(Value.SE_Value)

**Описание:**
Возвращает указатель после вызова глобальной функции .

**Параметры:**
**Value.SE_Value** - Указатель который нужно вернуть в скрипт.

**Пример:**
```
Function SE_InvokeGlobalFunction(FunctionName$)
	If SE_BL_Math(FunctionName$) Then Return
	If SE_BL_Str(FunctionName$) Then Return
	If SE_BL_Array(FunctionName$) Then Return
	
	If FunctionName="get_superglobal_var"  
		SE_ReturPointer(GetSuperglobalVar(SE_ToStringArg(0)))
	EndIf
End Function
```


### SE_ReturnArray(Array.SE_Array)

**Описание:**
Возвращает массив после вызова глобальной функции.

**Параметры:**
**Array.SE_Array** - Массив который нужно вернуть в скрипт.

**Пример:**
```
Function SE_InvokeGlobalFunction(FunctionName$)
	If SE_BL_Math(FunctionName$) Then Return
	If SE_BL_Str(FunctionName$) Then Return
	If SE_BL_Array(FunctionName$) Then Return
	
	If FunctionName="get_pos"  
		x#=EntityX(SE_IntArg(0))  
		y#=EntityY(SE_IntArg(0))  
		z#=EntityZ(SE_IntArg(0))  
		
		Local Array.SE_Array=SE_Array_Create()  
		Local Value.SE_Value  
		
		Value=SE_Array_AddElement(Array)  
		Value\ValueType=SE_FLOAT  
		Value\Value=x  
		
		Value=SE_Array_AddElement(Array)  
		Value\ValueType=SE_FLOAT  
		Value\Value=y  
		
		Value=SE_Array_AddElement(Array)  
		Value\ValueType=SE_FLOAT  
		Value\Value=z  
		
		SE_ReturArray(Array)  
	EndIf
End Function
```


# Выполнение пользовательских функций

## Выполнение функций


### SE_InvokeUserFunction(FuncPtr.SE_FuncPtr, GCCollect=True)

**Описание:**
Позволяет выполнить пользовательскую функцию описанную в скрипте.

**Параметры:**
**FuncPtr.SE_FuncPtr** - указатель на функцию, которую необходимо вызвать. Его можно получить с помощью функции SE_FindFunc()  
**GCCollect=True** - параметр очистки памяти. Необходим только виртуальной машине, чтобы не очистить память "раньше времени". Пользователь не должен изменять его

**Пример:**
```
Local Script.SE_Script=SE_LoadScriptText("my_script.txt")  
Local F.SE_FuncPtr=SE_FindFunc.SE_FuncPtr(Script, "my_function")  
SE_InvokeUserFunction(F)
```


### SE_FindFunc.SE_FuncPtr(Script.SE_Script, Name$)

**Описание:**
Осуществляет поиск нужной функции в скрипте.

**Параметры:**
**Script.SE_Script** - Скрипт в котором нужно найти функцию.  
**Name$** - Имя функции.

**Пример:**
```
Local Script.SE_Script=SE_LoadScriptText("my_script.txt")  
Local F.SE_FuncPtr=SE_FindFunc.SE_FuncPtr(Script, "my_function")  
SE_InvokeUserFunction(F)
```


## Передача параметров пользовательской функции


### SE_AddNullArg()

**Описание:**
Позволяет передать аргумент null перед вызовом пользовательской функции.

**Параметры:**
Отсутствуют.

**Пример:**
```
Local Script.SE_Script=SE_LoadScriptText("my_script.txt")
Local PrintAll.SE_FuncPtr=SE_FindFunc.SE_FuncPtr(Script, "print_all")  
SE_AddNullArg()
SE_AddIntArg(1)
SE_AddFloatArg(3.5)
SE_AddStringArg("hello!")
SE_AddPointerArg(myValue)
SE_AddArrayArg(myArray)
SE_InvokeUserFunction(PrintAll)
```


### SE_AddIntArg(Value%)

**Описание:**
Позволяет установить передать аргумент перед вызовом пользовательской функции (Целое число / SE_INT).

**Параметры:**
**Value%** - Значение передаваемого аргумента.

**Пример:**
```
Local Script.SE_Script=SE_LoadScriptText("my_script.txt")
Local PrintAll.SE_FuncPtr=SE_FindFunc.SE_FuncPtr(Script, "print_all")  
SE_AddNullArg()
SE_AddIntArg(1)
SE_AddFloatArg(3.5)
SE_AddStringArg("hello!")
SE_AddPointerArg(myValue)
SE_AddArrayArg(myArray)
SE_InvokeUserFunction(PrintAll)
```


### SE_AddFloatArg(Value#)

**Описание:**
Позволяет установить передать аргумент перед вызовом пользовательской функции (Число с плавающей точкой / SE_FLOAT).

**Параметры:**
**Value#** - Значение передаваемого аргумента.

**Пример:**
```
Local Script.SE_Script=SE_LoadScriptText("my_script.txt")
Local PrintAll.SE_FuncPtr=SE_FindFunc.SE_FuncPtr(Script, "print_all")  
SE_AddNullArg()
SE_AddIntArg(1)
SE_AddFloatArg(3.5)
SE_AddStringArg("hello!")
SE_AddPointerArg(myValue)
SE_AddArrayArg(myArray)
SE_InvokeUserFunction(PrintAll)
```


### SE_AddStringArg(Value$)

**Описание:**
Позволяет установить передать аргумент перед вызовом пользовательской функции (Строка / SE_STRING).

**Параметры:**
**Value$** - Значение передаваемого аргумента.

**Пример:**
```
Local Script.SE_Script=SE_LoadScriptText("my_script.txt")
Local PrintAll.SE_FuncPtr=SE_FindFunc.SE_FuncPtr(Script, "print_all")  
SE_AddNullArg()
SE_AddIntArg(1)
SE_AddFloatArg(3.5)
SE_AddStringArg("hello!")
SE_AddPointerArg(myValue)
SE_AddArrayArg(myArray)
SE_InvokeUserFunction(PrintAll)
```


### SE_AddPointerArg(Value.SE_Value)

**Описание:**
Позволяет установить передать аргумент перед вызовом пользовательской функции (Указатель / SE_POINTER).

**Параметры:**
**Value.SE_Value** - Значение передаваемого аргумента.

**Пример:**
```
Local Script.SE_Script=SE_LoadScriptText("my_script.txt")
Local PrintAll.SE_FuncPtr=SE_FindFunc.SE_FuncPtr(Script, "print_all")  
SE_AddNullArg()
SE_AddIntArg(1)
SE_AddFloatArg(3.5)
SE_AddStringArg("hello!")
SE_AddPointerArg(myValue)
SE_AddArrayArg(myArray)
SE_InvokeUserFunction(PrintAll)
```


### SE_AddArrayArg(Array.SE_Array)

**Описание:**
Позволяет установить передать аргумент перед вызовом пользовательской функции (Массив / SE_ARRAY).

**Параметры:**
**Array.SE_Array** - Передаваемый массив.

**Пример:**
```
Local Script.SE_Script=SE_LoadScriptText("my_script.txt")
Local PrintAll.SE_FuncPtr=SE_FindFunc.SE_FuncPtr(Script, "print_all")  
SE_AddNullArg()
SE_AddIntArg(1)
SE_AddFloatArg(3.5)
SE_AddStringArg("hello!")
SE_AddPointerArg(myValue)
SE_AddArrayArg(myArray)
SE_InvokeUserFunction(PrintAll)
```


# Создание экземпляров скрипта


### SE_CreateInstance.SE_Instance(Script.SE_Script)

**Описание:**
Создаёт экземпляр (инстанс) скрипта. Экземпляр позволяет обрабатывать, одним и тем же скриптом, разные наборы данных без повторной загрузки скрипта. Что существенно экономит память. При создании экземпляра, копируются переменные типа 'public', для последующей их обработки.

**Параметры:**
**Script.SE_Script** - Скрипт, экземпляр которого необходимо создать.

**Пример:**
```
Local Script.SE_Script=SE_LoadScriptText("Instance.txt")

; Create and set instance
Local Instance.SE_Instance=SE_CreateInstance(Script)
SE_SetInstance(Instance)

output = "Hello world"
SE_SetValue(SE_FindPublic(Script, "output"), "Hello world!", SE_STRING)

; Invoke function "_main"
Local Func.SE_FuncPtr=SE_FindFunc(Script, "_main")

SE_InvokeUserFunction(Func)

SE_UnsetInstance(Instance)
```


### SE_SetInstance(Instance.SE_Instance)

**Описание:**
Устанавливает экземпляр скрипта для обработки. Экземпляр необходимо установить перед выполнением пользовательской функции

**Параметры:**
**Instance.SE_Instance** - Экземпляр который необходимо установить.

**Пример:**
```
Local Script.SE_Script=SE_LoadScriptText("Instance.txt")

; Create and set instance
Local Instance.SE_Instance=SE_CreateInstance(Script)
SE_SetInstance(Instance)

output = "Hello world"
SE_SetValue(SE_FindPublic(Script, "output"), "Hello world!", SE_STRING)

; Invoke function "_main"
Local Func.SE_FuncPtr=SE_FindFunc(Script, "_main")

SE_InvokeUserFunction(Func)

SE_UnsetInstance(Instance)
```


### SE_UnsetInstance(Instance.SE_Instance)

**Описание:**
Производит возврат значений в экземпляр. Эту функцию необходимо вызвать после обработки экземпляра. Она сохраняет значения переменных типа public в экземпляр

**Параметры:**
**Instance.SE_Instance** - Экземпляр, значения которого необходимо вернуть.

**Пример:**
```
Local Script.SE_Script=SE_LoadScriptText("Instance.txt")

; Create and set instance
Local Instance.SE_Instance=SE_CreateInstance(Script)
SE_SetInstance(Instance)

output = "Hello world"
SE_SetValue(SE_FindPublic(Script, "output"), "Hello world!", SE_STRING)

; Invoke function "_main"
Local Func.SE_FuncPtr=SE_FindFunc(Script, "_main")

SE_InvokeUserFunction(Func)

SE_UnsetInstance(Instance)
```


# Переменные типа public

### SE_FindPublic.SE_Public(Script.SE_Script, Name$)

**Описание:**
Выполняет в скрипте поиск переменной типа public с заданным именем Name$. Возвращает Null если такой переменной не найдено

**Параметры:**
**Script.SE_Script** - Скрипт, в котором нужно найти переменную
**Name$** - Имя переменной которую нужно найти

**Пример:**
```
Local Script.SE_Script=SE_LoadScriptText("Instance.txt")

; Create and set instance
Local Instance.SE_Instance=SE_CreateInstance(Script)
SE_SetInstance(Instance)

output = "Hello world"
SE_SetValue(SE_FindPublic(Script, "output"), "Hello world!", SE_STRING)

; Invoke function "_main"
Local Func.SE_FuncPtr=SE_FindFunc(Script, "_main")

SE_InvokeUserFunction(Func)
```
