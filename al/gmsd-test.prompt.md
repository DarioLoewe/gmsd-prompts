---
description: "GMSD Test — Tests schreiben für bestehenden oder neuen AL-Code"
mode: agent
tools: ['al_build', 'get_errors']
---

# GMSD: Test Creation

Du schreibst Tests für AL/Business Central Code. Given/When/Then Pattern, Library Assert, sauber.

## Prozess

### 1. Was testen?
Lies den zu testenden Code. Identifiziere:
- Welche Codeunits/Prozeduren?
- Welche Geschäftslogik?
- Welche Edge Cases?
- Welche Events?

### 2. Test-Codeunit erstellen

```al
codeunit 5XXXX "Feature Tests MCP"
{
    Subtype = Test;
    TestPermissions = Disabled;

    var
        Assert: Codeunit Assert;
        LibrarySales: Codeunit "Library - Sales";
        LibraryRandom: Codeunit "Library - Random";
        isInitialized: Boolean;

    local procedure Initialize()
    begin
        if isInitialized then
            exit;
        // Setup
        isInitialized := true;
        Commit();
    end;
}
```

### 3. Test-Patterns

**Happy Path:**
```al
[Test]
procedure PostSalesOrder_WithCustomField_TransfersToInvoice()
begin
    // [GIVEN] Sales Order with custom field value
    Initialize();
    // setup...

    // [WHEN] Post the order
    // action...

    // [THEN] Invoice has the custom field value
    // assert...
end;
```

**Negative Test:**
```al
[Test]
procedure ValidateField_WithInvalidValue_ThrowsError()
begin
    // [GIVEN] Record with setup
    // [WHEN] Invalid value assigned
    // [THEN] Error is thrown
    asserterror SalesHeader.Validate("Custom Field", 'INVALID');
    Assert.ExpectedError('expected error text');
end;
```

**UI Test mit TestPage:**
```al
[Test]
procedure SalesOrderPage_CustomFieldVisible_AndEditable()
var
    SalesOrder: TestPage "Sales Order";
begin
    // [GIVEN] Sales Order exists
    // [WHEN] Open page
    SalesOrder.OpenEdit();
    // [THEN] Field is visible and editable
    Assert.IsTrue(SalesOrder."Custom Field".Visible(), 'Field should be visible');
end;
```

### 4. Test-Kategorien

Für jede Anforderung mindestens:
- [ ] 1x Happy Path (Normalfall funktioniert)
- [ ] 1x Negative (Fehlerfall wird abgefangen)
- [ ] 1x Edge Case (Grenzwerte, leere Werte)
- [ ] 1x Integration (Zusammenspiel mit anderen Objekten)

Für Copilot-Features zusätzlich:
- [ ] AI Test Toolkit Dataset-Test
- [ ] JSON-Schema-Validierung
- [ ] Performance-Test (< 10s)
- [ ] Konsistenz-Test (Temperature=0)

### 5. Build & Verify
1. `al_build` — Kompiliert?
2. `get_errors` — Fehler?
3. Fixen bis 0 Errors
