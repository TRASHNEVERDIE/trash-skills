---
name: python-django-rest-apis
description: Build maintainable Django REST Framework APIs with serializers, permissions, pagination, and query discipline.
---

# Python Django REST APIs

Build maintainable Django REST Framework APIs with serializers, permissions, pagination, and query discipline.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- A product needs CRUD plus auth quickly.
- Admin and API share one data model.
- List endpoints are slow or leak fields.
- Permissions differ per object.

## Workflow

1. **Model first.** Encode invariants in models and constraints, not only serializers.
2. **Split serializers.** Separate read, write, and admin shapes so fields never leak by accident.
3. **Set permissions explicitly.** Default deny, then grant per view and per object.
4. **Kill N+1 queries.** Select_related and prefetch_related on every list view; paginate always.
5. **Validate at the boundary.** Serializer validation plus database constraints as backstop.
6. **Version deliberately.** Keep URL versioning stable and deprecate with headers and dates.
7. **Test with APIClient.** Cover auth, permission denial, and pagination shape.

## Example

```python
class ItemViewSet(ModelViewSet):
    permission_classes = [IsAuthenticated]
    def get_queryset(self):
        return Item.objects.filter(owner=self.request.user)
            .select_related("category")
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Exposing every model field via fields = __all__.
- Checking permissions only in the frontend.
- Returning unbounded querysets from list views.
- Business logic scattered across views and signals.
- Trusting client-supplied owner or price fields.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
