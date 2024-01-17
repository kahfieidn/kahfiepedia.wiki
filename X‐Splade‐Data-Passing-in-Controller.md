```
<x-splade-data remember="some-key" local-storage>
<x-splade-form default="{ name: data.name }" action="{{ route('back-office.update', $pemohon->id) }}" confirm="Konfirmasi Submit Permohonan" confirm-text="Apakah anda yakin sudah memastikan seluruh berkas sesuai?" confirm-button="Ya, Saya Yakin!" cancel-button="Tidak, Masih ada yang salah!" method="PATCH">

                <x-splade-input @input="data.name = form.name" name="name" />
                <p>Your name is <span v-text="data.name" /></p>
                <x-splade-submit class="mt-3 py-2" label="Simpan Data" />

</x-splade-form>
</x-splade-data>
```

In doc
```
<x-splade-data remember="some-key" local-storage>
    <x-splade-form default="{ message: data.message }">
        <input
            @input="data.message = form.message"
            v-model="form.message"
        />

        {{-- or --}}

        <x-splade-input
            @input="data.message = form.message"
            name="message"
        />

    </x-splade-form>
</x-splade-data>
```