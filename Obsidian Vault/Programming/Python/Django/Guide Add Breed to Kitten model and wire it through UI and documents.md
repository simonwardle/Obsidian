
This guide walks you step‑by‑step to add a `breed` field to the Kitten model, update forms/pages to select it, and ensure documents pull breed from the database instead of hard-coded values. It’s tailored to your current project structure and patterns.

Estimated time: 30–60 minutes (including tests)

---

## 0) Prep

- Ensure your venv is ready (using the project’s interpreter):
    - `venv/bin/python manage.py check`
    - `venv/bin/python manage.py test -v 2`
- Create a branch: `git checkout -b feature/kitten-breed`

---

## 1) Model: add `breed` to Kitten (three-phase migration)

File: `main/models.py`

Add a ForeignKey to `Breed` on the `Kitten` model, placed alongside `colour`/`pattern`.

PHASE A — Add the column (temporarily nullable), then migrate

1. Edit models.py and add the field as nullable to avoid breaking existing rows:

```python
class Kitten(models.Model):
    SEX_CHOICES = [("Male", "Male"), ("Female", "Female")]

    litter = models.ForeignKey(Litter, related_name='kittens', on_delete=models.CASCADE)
    name = models.CharField(max_length=200, blank=True, null=True)
    pedigree_name = models.CharField(max_length=200, blank=True, null=True)
    registration_number = models.CharField(max_length=100, blank=True, null=True)
    microchip_number = models.CharField(max_length=100, blank=True, null=True)
    sex = models.CharField(max_length=10, choices=SEX_CHOICES)

    # TEMP: nullable during backfill phase
    breed = models.ForeignKey(Breed, on_delete=models.PROTECT, null=True, blank=True)

    colour = models.ForeignKey(Colour, on_delete=models.PROTECT)
    pattern = models.ForeignKey(Pattern, on_delete=models.PROTECT)
    status = models.ForeignKey(KittenStatus, on_delete=models.PROTECT)
    spayed_neutered = models.BooleanField(default=False)
    notes = models.TextField(blank=True, null=True)
    main_picture = models.ForeignKey('KittenPicture', on_delete=models.SET_NULL, null=True, blank=True, related_name='+')
```

2. Create and apply the schema migration:

- `venv/bin/python manage.py makemigrations main`
- `venv/bin/python manage.py migrate`

PHASE B — Backfill existing rows via a data migration, then migrate 3) Create an empty migration for the backfill:

- `venv/bin/python manage.py makemigrations main --empty -n backfill_kitten_breed`

4. Edit the generated migration and add the backfill logic:

```python
from django.db import migrations

def backfill_kitten_breed(apps, schema_editor):
    Kitten = apps.get_model('main', 'Kitten')
    qs = Kitten.objects.select_related('litter__dam__breed', 'litter__sire__breed')
    for k in qs:
        if k.breed_id:
            continue
        breed_id = None
        if k.litter_id:
            if getattr(k.litter.dam, 'breed_id', None):
                breed_id = k.litter.dam.breed_id
            elif getattr(k.litter.sire, 'breed_id', None):
                breed_id = k.litter.sire.breed_id
        if breed_id:
            Kitten.objects.filter(pk=k.pk).update(breed_id=breed_id)

class Migration(migrations.Migration):
    dependencies = [
        ('main', '<previous_migration_name>'),
    ]
    operations = [
        migrations.RunPython(backfill_kitten_breed, migrations.RunPython.noop)
    ]
```

5. Apply the backfill:

- `venv/bin/python manage.py migrate`

PHASE C — Enforce NOT NULL, then migrate 

6. Make the field required by removing `null=True, blank=True` in models.py:

```python
breed = models.ForeignKey(Breed, on_delete=models.PROTECT)  # now required
```

7. Create and apply the migration:

- `venv/bin/python manage.py makemigrations main`
- `venv/bin/python manage.py migrate`

Notes

- If any rows still have NULL breed after backfill (e.g., no dam/sire breed available), the final NOT NULL migration will fail. Fix those records or choose a default before Phase C.
- You can run tests faster during iteration with `--keepdb`:
    - `venv/bin/python manage.py test main -v 2 --keepdb`

---

## 2) Forms: include `breed` in Kitten forms

File: `main/forms.py`

- KittenForm (add form field + widget)
- KittenEditForm (ditto)

Suggested field ordering: after `sex`, before `colour`.

```python
class KittenForm(forms.ModelForm):
    class Meta:
        model = Kitten
        fields = [
            'litter', 'name', 'pedigree_name', 'registration_number', 'microchip_number',
            'sex', 'breed', 'colour', 'pattern', 'status', 'notes', 'spayed_neutered'
        ]
        widgets = {
            'breed': forms.Select(attrs={'class': 'form-select'}),
            # keep existing widgets for others
        }

class KittenEditForm(forms.ModelForm):
    class Meta:
        model = Kitten
        fields = [
            'litter', 'name', 'pedigree_name', 'registration_number', 'microchip_number', 'sex',
            'breed', 'colour', 'pattern', 'status', 'spayed_neutered', 'notes'
        ]
        widgets = {
            'breed': forms.Select(attrs={'class': 'form-select'}),
            # keep existing widgets for others
        }
```

If there’s validation for dropdowns, ensure `breed` has an appropriate queryset/empty_label if needed.

---

## 3) Templates: show/select breed

Update the kitten templates to include the `breed` field. You likely need to touch:

- `main/templates/main/edit_kitten.html` (ensure a label + `{{ form.breed }}` input appears near colour/pattern)
- `main/templates/main/manage_kittens.html` (if there’s a table/list, add a Breed column or ensure displayed)
- Any other kittten add/edit UI pages where forms are rendered

Tip: follow the pattern used for `colour`/`pattern` fields.

---

## 4) Admin: show breed for Kitten

File: `main/admin.py`

- In `KittenAdmin`, add `breed` to `list_display` and optionally to filters if useful.

```python
@admin.register(Kitten)
class KittenAdmin(admin.ModelAdmin):
    list_display = ("name", "litter", "sex", "breed", "colour", "status")
    list_filter = ("status", "breed", "sex", "colour")
```

---

## 5) Documents: use kitten.breed from DB, not hardcoded

You have two document generators in `main/kitten_views.py`:

- `generate_deposit_agreement`
- `generate_contract`

They already pass `kitten` in the template context, so templates/clauses can use `{{ kitten.breed.name }}` directly.

Action items:

1. Search for hardcoded breed strings in clauses/templates:
    - In the Django admin, check Contract Clauses and Templates content for any hardcoded breed text.
    - Replace any hardcoded breed with the variable: `{{ kitten.breed.name }}`.
2. If any render code was previously hacking the breed (e.g., using litter dam breed or a literal), update it to prefer the kitten’s own breed.

Pedigree generator (optional):

- In `main/views.py -> generate_pedigree`, when `animal_type == 'kitten'`:
    - Change `breed = animal.litter.dam.breed.name` to:

```python
breed = getattr(animal.breed, 'name', None) or animal.litter.dam.breed.name
```

This prefers the kitten’s own breed if present, falling back to dam’s breed.

---

## 6) Tests: update fixtures

Any test that creates a `Kitten` now must supply a `breed`.

Targets:

- `main/tests.py`:
    - In `KittenStatusTests.setUp` (and other places creating Kitten), add `breed=self.breed` when constructing Kitten objects.
    - In `RehomingTests.setUp`, add `breed=self.breed` to the Kitten creation.

Example:

```python
self.breed = Breed.objects.create(name="Test Breed")
...
self.kitten = Kitten.objects.create(
    litter=self.litter,
    name="Test Kitten",
    sex="Male",
    breed=self.breed,           # NEW
    colour=self.colour,
    pattern=self.pattern,
    status=self.status,
)
```

Run:

- `venv/bin/python manage.py test main -v 2`

---

## 7) Verify manually

- Edit Kitten: confirm Breed shows and saves
- Manage Kittens (if you added a column): Breed displays correctly
- Rehome page: if breed is shown, confirm it’s the kitten’s breed
- Generate Deposit Agreement & Contract: confirm breed appears from DB
- Generate Pedigree: shows kitten breed if set; else dam’s breed

---

## 8) Commit & rollout

- `git add -A && git commit -m "Kitten: add breed FK; wire to forms/admin/templates; documents use kitten.breed"`
- Merge via PR or fast‑forward per your workflow

---

## 9) Rollback plan

- If something goes wrong:
    - `git reset --hard <previous_commit>` (code)
    - `venv/bin/python manage.py migrate main <migration_before_breed>` (DB)

---

## Notes & tips

- If you want to keep the UI minimal, you can prefill breed when adding kittens from a litter by defaulting to the dam’s breed, but still allow overriding.
- Consider adding a filter by breed on Manage Kittens for convenience.
- Keep date/currency compact in tables (we already use `d M` and no‑pence formatting patterns).