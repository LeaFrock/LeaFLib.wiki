## BIT_COUNT

### version < 2022

```sql

CREATE FUNCTION [dbo].[CountBits]
(
@Input bigint
)
RETURNS int
AS
BEGIN

DECLARE @BitsIn tinyint = 0

IF @Input < 0 BEGIN -- To cope with negative numbers
SELECT @Input &= ~CONVERT(bigint, -9223372036854775808),
       @BitsIn = 1
END

WHILE @Input > 0 BEGIN
SET @Input &= @Input & (@Input - 1)
SET @BitsIn += 1
END

RETURN @BitsIn

END
GO

```