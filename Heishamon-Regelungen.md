## BagBag Hack
```
on @Defrosting_State then
  if @Defrosting_State == 1 then
    setTimer(1, 10);
  end
end

on timer=1 then
  if @Defrosting_State == 1 then
    $threshold = @Outside_Temp + 3;
    if (@Outside_Pipe_Temp > $threshold) && (@Eva_Outlet_Temp > $threshold) && (@Compressor_Freq == 0) then
      @SetExternalControl = 1;
      setTimer(2, 20);
    else
      setTimer(1, 10);
    end
  end
end
on timer=2 then
  @SetExternalControl = 0;
end
```