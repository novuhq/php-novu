# GetRequestResponseDto


## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `request`                                                                            | [Components\RequestLogResponseDto](../../Models/Components/RequestLogResponseDto.md) | :heavy_check_mark:                                                                   | Request details                                                                      |
| `traces`                                                                             | array<[Components\TraceResponseDto](../../Models/Components/TraceResponseDto.md)>    | :heavy_check_mark:                                                                   | Associated traces                                                                    |
| `redaction`                                                                          | [?Components\RedactionNoteDto](../../Models/Components/RedactionNoteDto.md)          | :heavy_minus_sign:                                                                   | Present when values were hidden or filtered.                                         |