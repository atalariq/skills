# Good and Bad Tests

## Good Tests: Behavior-Focused

Good tests describe WHAT the system does through public interfaces. They read like a specification.

```go
// ✅ Good: Tests the behavior "user can checkout with valid cart"
func TestCheckout_WithValidCart_CompletesOrder(t *testing.T) {
    cart := addItemsToCart(t, []Item{{Name: "Book", Price: 10.0}})
    order, err := Checkout(cart)
    assert.NoError(t, err)
    assert.Equal(t, StatusComplete, order.Status)
}
```

This test:
- Uses only the public `Checkout` function
- Describes a user-facing behavior
- Would survive if `Checkout` internals are refactored

## Bad Tests: Implementation-Coupled

Bad tests verify HOW the system works internally. They break during refactors even when behavior is correct.

```go
// ❌ Bad: Tests internal implementation details
func TestCheckout_CallsPaymentProcessor(t *testing.T) {
    mockPayment := &MockPaymentProcessor{}
    service := &CheckoutService{payment: mockPayment}
    service.Checkout(cart)
    assert.True(t, mockPayment.Called)
}
```

This test:
- Requires knowing about `CheckoutService` and its `payment` field
- Uses mocks for internal collaborators
- Will break if you rename `CheckoutService` or change the payment field

## Red Flags

A test is testing implementation if:

| Symptom                                      | Problem                         |
| -------------------------------------------- | ------------------------------- |
| Test breaks when you rename a function       | Testing structure, not behavior |
| Test mocks internal collaborators            | Testing how, not what           |
| Test checks database directly (bypasses API) | Testing side effects            |
| Test uses reflection or private field access | Testing internals                |

## Checklist

```
[ ] Test describes behavior, not implementation
[ ] Test uses public interface only
[ ] Test would survive internal refactor
[ ] Code is minimal for this test
[ ] No speculative features added
```
